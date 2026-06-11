# Research: sources/bpf-next/scripts/syscallnr.sh

Source group: `group-004191-6596a60a354d`
Grouped report: `Docs/researches/groups/group-004191-6596a60a354d_research.md`

## `sources/bpf-next/scripts/syscallnr.sh`
- Purpose: generates a header containing only `__NR_<prefix>syscalls`, i.e. count/high-water-mark metadata.
- Important symbols/configuration: options `--abis` and `--prefix`; rows are filtered then numerically sorted before the max syscall number is computed.
- Dependencies/integration: simpler companion to `syscallhdr.sh`, still driven by `syscall.tbl` format and shell text tools.
- Risks/study notes: assumes the largest syscall number plus one is the right count; sparse numbering is tolerated but still influences reported total.
