# Research: sources/bpf-next/arch/alpha/kernel/syscalls/Makefile

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/kernel/syscalls/Makefile`
- Purpose: build-time generator for Alpha syscall UAPI/kernel headers from `syscall.tbl`.
- Important symbols/config: creates generated output under `arch/$(SRCARCH)/include/generated/{uapi,}/asm`; runs `scripts/syscallhdr.sh` to emit `unistd_32.h` and `scripts/syscalltbl.sh` to emit `syscall_table.h`.
- Dependencies/integration/risk: tightly coupled to Kbuild `if_changed` and the shell scripts; the `$(shell mkdir -p ...)` side effect happens at parse time, so build reproducibility/debugging depends on standard Kbuild expectations.
