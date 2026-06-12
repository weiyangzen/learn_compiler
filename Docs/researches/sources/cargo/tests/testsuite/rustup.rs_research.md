# Research: sources/cargo/tests/testsuite/rustup.rs

## Purpose
This file simulates rustup-managed toolchains and tests Cargo’s behavior when executed through rustup proxies. It verifies ordinary builds under rustup, custom subcommands that intentionally escape rustup’s proxy chain, and `cargo install` warnings when the active toolchain is implicitly selected from a non-default source.

## Important APIs/data structures
- `make_exe(dest, name, contents, env) -> PathBuf`: local code-generation helper that writes a Rust source file, compiles it with `rustc`, and moves the resulting executable into place.
- `prepend_path(path)`: prepends a directory to `PATH` so the tests can force proxy resolution.
- `RustupEnvironment`: struct carrying the simulated `~/.cargo/bin`, `~/.rustup`, and toolchain cargo path.
- `RustupEnvironmentBuilder`: builder that assembles a fake rustup installation with configurable proxy behavior and injected environment variables.
- `real_rustc_wrapper(bin_dir, message)`: helper that creates a `rustc` shim which logs a message and forwards to the actual compiler while carefully restoring relevant rustup env vars.
- `cargo_install_with_toolchain_source(source, stderr)`: shared helper that performs an install in the simulated proxy environment and checks the expected warning transcript.

## Control flow
- The builder first creates a toolchain bin directory under `~/.rustup/toolchains/test-toolchain/bin`, installs a rustc wrapper there, optionally places the real Cargo-under-test there, and then creates hard-linked proxy executables in `~/.cargo/bin` for `cargo`, `rustc`, and `rustup`.
- `typical_rustup` uses that environment to run `cargo check` through the proxy chain, first with a complete toolchain and then after deleting the toolchain cargo executable to mimic a linked toolchain missing cargo. In both cases, Cargo should still drive compilation through the proxied rustc.
- `custom_calls_other_cargo` creates a `cargo-custom` subcommand under `~/.cargo/bin`; the subcommand rewrites `PATH` to point at a separate custom toolchain and invokes `cargo check`, proving it can bypass the rustup proxies despite inheriting rustup-related env vars.
- The remaining tests all funnel through `cargo_install_with_toolchain_source`, varying `RUSTUP_TOOLCHAIN_SOURCE` to represent default, CLI, env, path override, toolchain file, unset, and unrecognized sources.
- Those install tests assert that warnings are emitted only for the implicit override cases Cargo understands (`env`, `path-override`, `toolchain-file`) and not for default, CLI, unset, or unrecognized sources.

## Dependencies
- Standard library filesystem, environment, path, and formatting APIs for executable synthesis and proxy layout.
- Internal prelude plus `cargo_process`, `process`, `execs`, and install assertion helpers from `cargo_test_support`.
- `cargo_util::paths::resolve_executable` to locate the real rustc.

## Integration points
- Cargo invocation through rustup-style PATH proxies.
- rustup environment variables such as `RUSTUP_TOOLCHAIN`, `RUSTUP_TOOLCHAIN_SOURCE`, and `RUSTUP_HOME`.
- Custom subcommand execution model (`cargo-<name>` discovery via PATH).
- `cargo install` warning logic for implicit toolchain overrides.
- Executable installation into `cargo_home()`.

## Risks
- The tests depend on successfully compiling helper executables at runtime, so they are heavier and more environment-sensitive than ordinary harness-only tests.
- PATH and hard-link behavior differ across platforms; one scenario is explicitly disabled on Windows.
- The proxy model bakes in current rustup conventions, so changes in rustup’s environment contract could invalidate assumptions here.
- Warning coverage is string-sensitive and tied to the current taxonomy of toolchain sources.

## Test/build signals
- Stderr output from helper executables (`proxy running`, `real rustc running`, `custom command running`) is a primary signal that the intended proxy path was exercised.
- Successful `cargo check` and `cargo install` transcripts prove the fake rustup environment still lets Cargo compile and install packages.
- Install tests additionally assert the presence or absence of the override warning, which is the specific behavioral contract under test.
- `assert_has_installed_exe(cargo_home(), "foo")` gives a concrete postcondition for install success.
