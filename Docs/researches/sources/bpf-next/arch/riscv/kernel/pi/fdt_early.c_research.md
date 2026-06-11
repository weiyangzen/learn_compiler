# Research: sources/bpf-next/arch/riscv/kernel/pi/fdt_early.c

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/pi/fdt_early.c`
- Purpose: early DT parsing helpers for KASLR seed extraction, CPU ISA-extension presence checks, and MMU mode discovery.
- Important symbols: `get_kaslr_seed()`, `fdt_early_match_extension_isa()`, `set_satp_mode_from_fdt()`, `isa_string_contains()`.
- Dependencies: libfdt, simple DT node-name/status parsing, fallback parsing of deprecated `riscv,isa`.
- Integration role: used in the pre-init PIE phase where normal OF code is unavailable.
- Risks: string parsing is deliberately lightweight and only handles the visible ISA formatting rules here. It checks the first enabled CPU for `mmu-type`, not all CPUs.
- Study notes: `get_kaslr_seed()` zeroes the DT property in place after reading, preventing later accidental reuse.
