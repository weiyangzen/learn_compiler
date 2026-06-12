# Research: sources/cargo/benches/benchsuite/src/lib.rs

## Purpose
This library provides reusable fixture setup for Cargo performance benchmarks. It creates an isolated Cargo home, clones a pinned crates.io index snapshot, unpacks captured workspaces, and builds `GlobalContext` values tuned for benchmark stability.

## Important APIs/Data Structures
- `fixtures!` macro instantiates `Fixtures` from `CARGO_TARGET_TMPDIR`.
- `Fixtures` stores the benchmark temp root and exposes helpers for paths such as `root`, `target_dir`, `cargo_home`, `index`, and `workspaces_path`.
- `CRATES_IO_COMMIT` pins the exact crates.io-index snapshot used for repeatable results.
- `make_context` returns a configured `GlobalContext`.

## Control Flow
- `Fixtures::new` runs a full setup pipeline: create Cargo home, create target dir, clone index, unpack workspaces.
- `create_home` writes `config.toml` that replaces `crates-io` with a local file URL registry snapshot.
- `clone_index` initializes a bare repo if needed, fetches a single pinned commit from `rust-lang/crates.io-index-archive`, and updates `main`.
- `unpack_workspaces` expands each adjacent `.tgz` archive into the benchmark workspace directory.
- `workspaces` enumerates unpacked workspaces or a user override from `CARGO_BENCH_WORKSPACES`, with Windows-specific filtering for long-path failures.

## Dependencies
- Depends on `git` being installed for index snapshot fetching.
- Uses `flate2` and `tar` to unpack workspace archives.
- Uses `url::Url` to build a file-based registry source for Cargo configuration.
- Depends on Cargo internals via `GlobalContext`.

## Integration Points
- Central setup utility for `resolve`, `workspace_initialization`, and any other benchsuite benchmarks.
- The target-dir precreation is specifically tied to Cargo's expensive `.rustc_info.json` generation behavior.

## Risks
- Network fetches from GitHub make first-time setup dependent on external availability.
- The pinned index commit is deliberate for comparability, but it can also drift away from modern ecosystem behavior.
- Windows path-length filtering means cross-platform benchmark corpora are not identical.

## Test/Build Signals
- CI smoke-tests compilation and limited target execution.
- Benchmark correctness signals include successful index fetch, archive unpacking, and clean workspace enumeration.
