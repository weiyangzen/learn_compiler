# Research: sources/gcc/libffi/generate-darwin-source-and-headers.py

## Purpose
This script materializes Darwin-specific libffi source/header bundles for iOS, macOS, tvOS, and watchOS. It copies common files, duplicates backend sources per architecture, runs per-target `configure`, and synthesizes umbrella headers that dispatch to arch-specific generated headers.

## Important APIs/Data Structures
The file models each Apple target as a small class with attributes like `target`, `sdk`, `arch`, `src_dir`, `src_files`, `prefix`, and `suffix`. Key helpers are `mkdir_p`, `move_file`, `copy_files`, `copy_src_platform_files`, `build_target`, and `generate_source_and_headers`; `platform_headers` is a `defaultdict(set)` that accumulates header variants to merge.

## Control Flow
`generate_source_and_headers()` copies common `src/*.c` and `include/*.h`, then conditionally stages platform-specific backend files into `darwin_*` directories. It next calls `build_target()` for each enabled platform, which runs `../configure` with `xcrun`-driven tool variables, copies generated headers out of the build tree, and records their architecture tags. Finally it writes merged headers in `darwin_common/include/` that select the correct generated header via preprocessor guards.

## Dependencies
It depends on Python's `subprocess`, `os`, `errno`, `collections`, `glob`, and `argparse` modules plus Apple command-line tooling via `xcrun`, `clang`, `ld`, and target SDKs. It also assumes the backend source trees like `src/aarch64`, `src/arm`, and `src/x86` follow the expected filenames.

## Integration Points
The script consumes the same backend sources summarized elsewhere in this batch, especially `src/aarch64/*` and `src/arm/*`, and turns their generated headers into Apple-specific delivery artifacts. Its output layout (`darwin_common`, `darwin_ios`, `darwin_osx`, `darwin_tvos`, `darwin_watchos`) is downstream-facing packaging glue rather than runtime libffi logic.

## Risks
The platform lists are fully hard-coded, so new Apple architectures or changed deployment minimums require manual updates. Header merge order comes from a `set`, so output inclusion order is not stable, which is harmless semantically but noisy for reproducibility and diffs.

## Test/Build Signals
Successful runs create populated `darwin_*` directories and per-platform `build_<sdk>-<arch>` trees, then emit merged headers under `darwin_common/include/`. Build failures will surface through `subprocess.check_call()` during per-target `configure`, so the script's primary signal is configure success across the requested Apple targets.
