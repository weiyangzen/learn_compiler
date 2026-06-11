# Research: sources/bpf-next/arch/x86/boot/compressed/idt_64.c

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/idt_64.c`
- Purpose: constructs and loads early 64-bit IDT entries for the decompressor, with two setup stages.
- Important symbols/configuration: `set_idt_entry()`, `load_stage1_idt()`, `load_stage2_idt()`, `cleanup_exception_handling()`.
- Dependencies/integration: uses `boot_idt`/`boot_idt_desc` from `head_64.S`, handler entrypoints from `idt_handlers_64.S`, and SEV status/handlers when enabled.
- Integration role: stage 1 installs the minimum handler set needed before full identity-map setup; stage 2 adds #PF and NMI handling and the later #VC path used after GHCB/page-table setup.
- Risks: incorrect gating of #VC handlers can break encrypted guests; `cleanup_exception_handling()` zeros the IDT, so anything after that cannot rely on decompressor exception support.
- Study notes: stage 2 always installs `boot_page_fault` and `boot_nmi_trap`, and conditionally installs `boot_stage2_vc` only when guest type detection says it is needed.
