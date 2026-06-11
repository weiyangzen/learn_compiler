# Research: sources/bpf-next/arch/loongarch/kernel/rethook_trampoline.S

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/rethook_trampoline.S`
Purpose: assembly trampoline that captures a full base-register frame, invokes the C rethook callback, and resumes at the callback-selected return address. Important symbols are `arch_rethook_trampoline`, plus save/restore macros that populate pt_regs-like slots including synthesized `PT_CRMD` and `PT_R3`. Dependencies are stackframe macros, CSR_CRMD access, and `arch_rethook_trampoline_callback()`. Integration role: actual control-transfer target installed by `arch_rethook_prepare`. Risks/study notes: only base register state is saved, not FP/SIMD; callback must treat the constructed frame as the authoritative interrupted context.
