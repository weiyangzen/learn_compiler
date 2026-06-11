# Research: sources/bpf-next/scripts/check-uapi.sh

Source group: `group-004182-4908becf8cad`
Grouped report: `Docs/researches/groups/group-004182-4908becf8cad_research.md`

## `sources/bpf-next/scripts/check-uapi.sh`
- Purpose: ABI compatibility checker for installed UAPI headers across git refs or dirty-tree changes using `headers_install`, compile-to-shared-object, and `abidiff`.
- Important symbols: `gen_suppressions()` builds libabigail suppressions for common enum-tail and padding patterns; `install_headers()` materializes header trees for two refs; `compare_abi()` compiles each header and compares the resulting binary ABIs; exit codes distinguish success, ABI failure, and prerequisite failure.
- Dependencies/integration: depends on Git, `make headers_install`, `abidiff`, a working cross/compiler toolchain, and architecture selection. It skips headers listed as non-compilable by `usr/include/Makefile`.
- Risks/study notes: this is sophisticated but heuristic. It only checks headers that existed in the older ref, ignores pure additions, and can optionally ignore ambiguous layout growth. Runtime cost scales with header count and parallelism. Good study path: prerequisites -> header install trees -> per-header compile -> `abidiff` filtering.
