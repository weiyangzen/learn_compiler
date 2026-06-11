# Research: sources/bpf-next/arch/riscv/kernel/pi/Makefile

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/pi/Makefile`
- Purpose: builds the position-independent early-boot helper objects used before the full kernel is relocated/initialized.
- Important symbols/config: PIE flags, LTO disablement, `--prefix-symbols=__pi_`, `.init.pi` section prefixing, copied-in libfdt/string/ctype sources.
- Dependencies: shared libfdt and lib helpers, objcopy-based symbol/section rewriting.
- Integration role: produces self-contained early helpers for DT parsing, command line extraction, KASLR seed retrieval, and SATP mode decisions.
- Risks: early code intentionally disables fortify, stack protector, unwind info, and exports; these objects must remain freestanding-safe.
- Study notes: all exported helpers are prefixed `__pi_` by objcopy rather than in source.
