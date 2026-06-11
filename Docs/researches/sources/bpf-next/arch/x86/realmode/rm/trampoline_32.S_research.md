# Research: sources/bpf-next/arch/x86/realmode/rm/trampoline_32.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rm/trampoline_32.S`
Purpose: 32-bit AP startup trampoline from real mode into protected mode, then into kernel 32-bit startup. Important symbols: `trampoline_start`, `startup_32`, `trampoline_header` with `tr_start` and `tr_gdt`. Dependencies: `LJMPW_RM`, IDT/GDT descriptors, `pa_startup_32`, shared `trampoline_common.S`. Integration role: runtime C code fills `trampoline_header` so APs can jump into `startup_32_smp`. Risks/study notes: stackless entry and 16-bit operand-size constraints explain explicit `lgdtl`/`lidtl` usage.
