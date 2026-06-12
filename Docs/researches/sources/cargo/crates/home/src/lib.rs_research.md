# Research: sources/cargo/crates/home/src/lib.rs

## Purpose
Exports Cargo/rustup's canonical definitions of `home_dir`, `cargo_home`, and `rustup_home`, deliberately avoiding the standard library's Windows `HOME` behavior.

## Important APIs/data structures
- Public module `env`.
- Public functions:
  - `home_dir() -> Option<PathBuf>`
  - `cargo_home() -> io::Result<PathBuf>`
  - `cargo_home_with_cwd(cwd: &Path) -> io::Result<PathBuf>`
  - `rustup_home() -> io::Result<PathBuf>`
  - `rustup_home_with_cwd(cwd: &Path) -> io::Result<PathBuf>`

## Control flow
- Each public function is a thin wrapper over the corresponding `env::*_with_env` helper using `env::OS_ENV`.
- The file mostly serves as the stable external API and documentation layer over the lower-level environment abstraction.

## Dependencies
- Internal: `env` module.
- Std: `io`, `Path`, `PathBuf`.

## Integration points
- This is the crate boundary consumed by Cargo, rustup, and any downstream users of `home`.
- Extensive docs explain the semantic contract and examples for callers.

## Risks
- Public docs state the crate is not intended for general external use and may change, so callers outside Cargo/rustup assume churn risk.
- Semantic correctness depends on `env.rs`; this file itself adds little validation.

## Test/build signals
- No inline tests.
- Build signal is the minimal wrapper design, which limits the chance of divergence from the lower-level implementation.
