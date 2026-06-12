# Research: sources/cargo/crates/home/src/env.rs

## Purpose
Provides an injectable environment abstraction so Cargo/rustup home-directory logic can be tested without mutating process-global environment state.

## Important APIs/data structures
- `Env` trait with `home_dir`, `current_dir`, and `var_os`.
- `OsEnv`: production implementation that forwards to `std::env`.
- `OS_ENV`: global instance of `OsEnv`.
- Helper functions:
  - `home_dir_with_env`
  - `cargo_home_with_env`
  - `cargo_home_with_cwd_env`
  - `rustup_home_with_env`
  - `rustup_home_with_cwd_env`

## Control flow
- `cargo_home_with_env` and `rustup_home_with_env` first read the current working directory, then delegate to the `_with_cwd_env` variant.
- Each `_with_cwd_env` function:
  - checks the relevant env var (`CARGO_HOME` or `RUSTUP_HOME`) and ignores empty values.
  - returns it directly if absolute.
  - joins it against `cwd` if relative.
  - otherwise falls back to `<home>/.cargo` or `<home>/.rustup`.
  - returns an `io::Error` if no home directory can be determined.

## Dependencies
- Std only: `OsString`, `io`, `Path`, `PathBuf`.

## Integration points
- `home::cargo_home`, `home::rustup_home`, and related public wrappers in `lib.rs` delegate here with `OS_ENV`.
- Test harnesses or rustup internals can inject custom `Env` implementations for deterministic behavior.

## Risks
- Uses deprecated `std::env::home_dir` semantics through the trait contract; upstream platform quirks are inherited.
- Relative env vars depend on `current_dir`, so failures there block home resolution.
- Error kinds are generic `Other`, which limits machine-readable diagnosis.

## Test/build signals
- No unit tests in this file.
- The file is structured for in-process testing, so its main signal is testability rather than embedded assertions.
