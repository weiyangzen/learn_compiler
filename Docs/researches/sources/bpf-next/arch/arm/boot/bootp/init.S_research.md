# Research: sources/bpf-next/arch/arm/boot/bootp/init.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/bootp/init.S`
- Purpose: early assembly stub prepended to `bootpImage`; relocates the embedded initrd and appends an `ATAG_INITRD2` entry before jumping into the embedded kernel.
- Important symbols/config: `_start`, `move`, and the `data` object carrying `initrd_start`, `initrd_phys`, `initrd_size`, ATAG constants, and `params_phys`.
- Dependencies/integration: relies on linker-provided symbols from `bootp/Makefile`; transfers control to `kernel_start` from `kernel.S`; expects an ATAG list or synthesizes `ATAG_CORE`.
- Risks/study notes: the copy loop assumes 32-byte chunking and no overlap problems beyond its simple forward move; this path is ATAG-only and predates DT-first boot flows.
