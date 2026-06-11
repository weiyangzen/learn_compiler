# Research: sources/bpf-next/arch/mips/kernel/syscalls/Makefile

Source group: `group-000789-40a9e770d821`
Grouped report: `Docs/researches/groups/group-000789-40a9e770d821_research.md`

## `sources/bpf-next/arch/mips/kernel/syscalls/Makefile`
- Purpose: generate MIPS syscall UAPI and internal header files from ABI-specific syscall tables.
- Important symbols/configuration: `uapi`/`kapi` output dirs, generator scripts `syscallhdr.sh`, local `syscallnr.sh`, `syscalltbl.sh`, per-target prefixes `sysnr_pfx_unistd_nr_*`, and targets for `unistd_*.h`, `unistd_nr_*.h`, and `syscall_table_*.h`.
- Dependencies/integration: consumes `syscall_{n32,n64,o32}.tbl`; output feeds generated asm/uapi headers under `arch/$(SRCARCH)/include/generated/...`.
- Risks: uses `$(shell mkdir -p ...)` at parse time; correctness of generated syscall-count headers depends on table sorting/filtering and on `sysnr_abis_*` provided by Kbuild context.
- Study notes: this is the build glue for the syscall manifest files below.
