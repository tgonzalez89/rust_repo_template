# project-name

A short description of project-name.

A Rust library and CLI starter with strict validation. The toolchain is defined in
[rust-toolchain.toml](rust-toolchain.toml); package settings live in
[Cargo.toml](Cargo.toml).

## Use This Template

1. Select **Use this template** on GitHub (first enable **Template repository**
   in this repository's settings), or copy it without `.git` or `target`.
2. Replace `project-name` with your kebab-case package/binary name and
   `project_name` with its snake_case Rust crate name throughout tracked files.
   For example: `my-project` and `my_project`. VS Code's workspace replacement
   works across platforms. Do not edit generated output under `target`.
3. Update the description, repository URL, keywords, and categories in
   [Cargo.toml](Cargo.toml), this README, and the copyright owner in [LICENSE](LICENSE).
4. Run `cargo generate-lockfile` to update the package name in `Cargo.lock`.
5. Follow the setup and checks below. Keep `publish = false` until intentionally
   preparing a crates.io release; replace all placeholder metadata first.

Commit `Cargo.lock` for reproducible development, including for libraries.
Downstream library consumers resolve their own locks.

## Development Setup

Install [rustup](https://rustup.rs/). Windows needs Visual Studio Build Tools with
**Desktop development with C++** and a Windows SDK for the MSVC linker. Linux
needs a C linker/build toolchain; macOS needs Xcode Command Line Tools.

These commands work in PowerShell, bash, and zsh:

```text
rustup show
cargo build --locked
cargo run --locked
cargo run --locked -- Rust
```

`rustup show` installs the toolchain and components selected by
[rust-toolchain.toml](rust-toolchain.toml). The CLI prints `Hello, World!` by default
and accepts an optional name. The library exposes `project_name::greet`.

Cargo will download and build project dependencies as you add them.

## Git Hooks

Install [pre-commit](https://pre-commit.com/#installation), then run:

```text
pre-commit install --install-hooks
pre-commit run --all-files
```

The hooks check file hygiene, formatting, Clippy, and Conventional Commit
messages. The first run downloads hook environments. `--all-files` checks
Git-tracked files; the commit-message hook runs when committing.

## Checks

Run checks locally:

```text
cargo fmt --all -- --check
cargo lint
cargo test-all
cargo docs
cargo test-all --release
```

Useful development commands:

```text
cargo fmt --all
cargo clippy --fix --allow-dirty --all-targets --all-features
cargo docs --open
cargo tree --duplicates
```

Review automated fixes and rerun `cargo lint`. Aliases live in
[.cargo/config.toml](.cargo/config.toml) and use `--locked` to reject stale lockfiles.
`cargo test-all` includes doctests (unlike `cargo test --all-targets`). Clippy checks
every target.

## Strictness Policy

Lint settings are defined in [Cargo.toml](Cargo.toml), with documentation-build
flags in [.cargo/config.toml](.cargo/config.toml). Formatting settings live in
[rustfmt.toml](rustfmt.toml).

Prefer narrowly scoped, justified exceptions over weakening project-wide checks.
Use `#[expect(clippy::lint_name, reason = "explanation")]` for lint exceptions so
stale exceptions are reported. Fallible tests can return `Result` instead of
unwrapping errors. Linting is not a proof of correctness or security.

## Dependencies

Use `cargo add crate-name` to add dependencies and update the lockfile. Add
dependencies only when needed. Use `cargo update` to update the lockfile.

## Maintenance

When upgrading Rust, review [rust-toolchain.toml](rust-toolchain.toml) and the
`package.rust-version` and `package.edition` settings in [Cargo.toml](Cargo.toml),
then run every check. Compiler and Clippy updates may introduce new lint failures.

Tune release-profile settings in [Cargo.toml](Cargo.toml) from measurements.

## Editor And Layout

Accept the workspace's recommended VS Code extensions: rust-analyzer, CodeLLDB,
TOML, and EditorConfig support. Rust formats on save; rust-analyzer uses Clippy
across targets with all features. Build/test tasks and CLI/test debugger
configurations are included. CodeLLDB may need additional platform setup.

```text
.cargo/config.toml          Cargo aliases and strict rustdoc flags
.pre-commit-config.yaml     Git hook configuration
.vscode/                    Editor, tasks, and debugger configuration
src/lib.rs                  Documented reusable library API
src/main.rs                 Thin CLI entry point
tests/greeting.rs           Library integration tests
tests/cli.rs                CLI subprocess integration tests
Cargo.toml                  Package metadata, lints, release profile
Cargo.lock                  Committed resolution for reproducibility
rust-toolchain.toml         Rust toolchain and components
rustfmt.toml                Formatting settings
```

Keep reusable behavior in the library and entry points thin. Remove `src/main.rs`,
`tests/cli.rs`, and the CLI debugger configuration for a library-only project.
`--all-features` does not test every feature combination: add default/no-default
feature and target-specific jobs when relevant. Consider Miri or fuzzing for
suitable projects; neither is a stable default gate here.

## License

See [LICENSE](LICENSE).
