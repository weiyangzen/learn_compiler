# Research: sources/bpf-next/arch/arm/boot/bootp/Makefile

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/bootp/Makefile`
- Purpose: builds `bootpImage`, a combined zImage+initrd wrapper with fixed physical addresses.
- Important symbols/config: derives `PARAMS_PHYS` and `INITRD_PHYS` from `PHYS_OFFSET`, uses `initrd_offset-*` defaults for a few legacy platforms, and passes `initrd_phys`/`params_phys` linker symbols into `bootp.lds`.
- Dependencies/integration: packages `arch/arm/boot/zImage` via `kernel.o` and the user-supplied `INITRD` via `initrd.o`; uses `init.S` as the stub that relocates the initrd and appends ATAGs.
- Risks/study notes: address assumptions are strict (`PARAMS_PHYS` within 4 MB of `ZRELADDR`, initrd in RAM); build fails unless `PHYS_OFFSET`/`PARAMS_PHYS`, `INITRD_PHYS`/`INITRD_OFFSET`, and `INITRD` are provided coherently.
