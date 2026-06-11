# Research: sources/bpf-next/scripts/syscallhdr.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/syscallhdr.sh`
- Purpose: generates a UAPI-style header of `__NR_*` syscall number macros from a syscall table.
- Important symbols/configuration: options `--abis`, `--emit-nr`, `--offset`, `--prefix`; include guard derived from output filename; `grep` filters matching ABI rows and loop emits defines.
- Dependencies/integration: expects input lines in `syscall.tbl` format and standard shell tools (`grep`, `sed`, `basename`, `tr`). Used in build generation for arch syscall headers.
- Risks/study notes: ABI filtering is regex-based and unsorted; the last seen `nr` drives `__NR_*syscalls`, so input order must already be sane.
