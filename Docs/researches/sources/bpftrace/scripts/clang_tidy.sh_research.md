# Research: sources/bpftrace/scripts/clang_tidy.sh

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/scripts/clang_tidy.sh`
- Purpose: Configures/builds the project and runs `run-clang-tidy` against source/test C++ files.
- Important symbols/configuration: `BUILD_DIR=build-clang-tidy`, optional `-u` to set `FIX=-fix`, explicit regex excluding `libbpf` and limiting to `src|tests`.
- Dependencies/integration: Used by the clang-tidy workflow and depends on Nix-provided clang tooling.
- Risks and study notes: Builds the full project to generate headers/compile commands; file regex is intentionally explicit to avoid generated-parser noise.
