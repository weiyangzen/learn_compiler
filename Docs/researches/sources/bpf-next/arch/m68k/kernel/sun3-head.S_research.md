# Research: sources/bpf-next/arch/m68k/kernel/sun3-head.S

Source group: `group-000762-c63764dfe7fb`
Grouped report: `Docs/researches/groups/group-000762-c63764dfe7fb_research.md`

## `sources/bpf-next/arch/m68k/kernel/sun3-head.S`
- Separate early boot path for Sun-3: sets function codes/context, mirrors bootloader segment mappings into kernel virtual space, disables caches, switches to kernel stack, runs `sun3_init`, `base_trap_init`, and `start_kernel`.
- Important symbols: `swapper_pg_dir`, `pg0`, `kernel_pmd_table`, `kernel_pg_dir`, `availmem`, low-level Sun-3 control register constants.
- Integration/risk/study notes: this is not the generic `head.S` flow; it assumes Sun-3 MMU/segment hardware and 8 KiB pages. Boot mapping migration is the key behavior to study.
