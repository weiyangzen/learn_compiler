# Research: sources/bpf-next/arch/x86/boot/compressed/idt_handlers_64.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/idt_handlers_64.S`
- Purpose: assembly entry stubs for early decompressor exceptions.
- Important symbols/configuration: `EXCEPTION_HANDLER` macro; handlers `boot_page_fault`, `boot_nmi_trap`, `boot_stage1_vc`, `boot_stage2_vc`.
- Dependencies/integration: builds a `pt_regs`-like stack frame and calls C handlers defined elsewhere; uses `ORIG_RAX` offset from `../../entry/calling.h`.
- Integration role: bridges raw interrupt/trap entry to C-level early fault handling before the normal kernel IDT/entry machinery exists.
- Risks: stack layout must match the C handlers’ expectations; error-code vs non-error-code vectors are differentiated manually in macro use.
- Study notes: all handlers return via `iretq`; for vectors without CPU-pushed error code, the macro synthesizes one by pushing `0`.
