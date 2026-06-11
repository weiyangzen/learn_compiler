# Research: sources/bpf-next/scripts/relocs_check.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/relocs_check.sh`
Filters `objdump -R` relocation output for `vmlinux` by removing relocations caused by unresolved weak symbols, then leaves the remaining suspicious relocations to architecture-specific checkers. It integrates `objdump` and `nm` outputs; risk is parser dependence on exact tool output and the narrow weak-symbol heuristic.
