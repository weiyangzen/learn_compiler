# Research: sources/bpf-next/arch/arm/tools/Makefile

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm/tools/Makefile`
- Generates ARM syscall-related build artifacts: assembly call tables (`calls-oabi.S`, `calls-eabi.S`), kernel header `unistd-nr.h`, UAPI syscall headers, and `mach-types.h`.
- Dependencies are `syscall.tbl`, shell generators under `scripts/`, and `syscallnr.sh`. Integration role is ABI generation; risks are mostly build/ABI drift if `syscall.tbl` format changes or generated outputs are consumed by mixed OABI/EABI configurations.
