# Research: sources/bpf-next/arch/x86/boot/compressed/head_64.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/head_64.S`
- Purpose: 64-bit compressed-kernel bootstrap from 32-bit and 64-bit entry paths, including long-mode transition, early page-table setup, relocation, IDT/GDT setup, 5-level paging reconfiguration, and entry into `extract_kernel`.
- Important symbols/configuration: `startup_32`, `startup_64`, `.Lrelocated`, `gdt64`, `boot_idt`, `pgtable`, `top_pgtable`; conditional SEV setup via `startup32_load_idt`, `get_sev_encryption_bit`, `sev_enable`.
- Dependencies/integration: calls `verify_cpu`, `load_stage1_idt`, `configure_5level_paging`, `load_stage2_idt`, `initialize_identity_maps`, `extract_kernel`; includes `../../kernel/verify_cpu.S`.
- Integration role: it is the main x86_64 decompressor launcher and the bridge between bootloader-provided environment and the C decompressor/runtime exception handlers.
- Risks: many mode transitions and page-table mutations under early-boot constraints; comments explicitly note ABI-fixed entry offsets; direct bootloader entry must already have identity mappings for critical regions.
- Study notes: `rva(X)` avoids generating unwanted runtime relocations in `.head.text`; `%r15` preserves `boot_params` across C calls once in 64-bit mode.
