# Research: sources/bpf-next/scripts/atomic/gen-atomics.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/atomic/gen-atomics.sh`
- Purpose: orchestration script that regenerates multiple atomic headers and Rust helper C glue in one pass.
- Important symbols: the here-doc lists generator script -> output header mappings; after each generation it appends a `sha1sum` comment to the generated file.
- Dependencies/integration: expects sibling generator scripts and writes under `include/linux/...` and `rust/helpers/atomic.c` relative to the kernel tree.
- Risks/study notes: the trailing hash acts as a cheap content marker for generated artifacts. The script hardcodes `/bin/sh` for sub-generators and assumes output directories already exist.
