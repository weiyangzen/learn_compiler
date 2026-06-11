# Research: sources/bpf-next/arch/x86/include/asm/apm.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/apm.h`
- Purpose: inline assembly wrappers for calling legacy APM BIOS entry points in 32-bit mode.
- Important symbols: `APM_DO_ZERO_SEGS`/`APM_DO_POP_SEGS`, `apm_bios_call_asm()`, `apm_bios_call_simple_asm()`.
- Dependencies/integration: assumes external `apm_bios_entry` far-call target and x86 segment register conventions; optional `APM_ZERO_SEGS` changes segment sanitization.
- Risks/study notes: raw BIOS `lcall` path is fragile and architecture-specific; carry flag is marshaled into return state with `setc`; only visible for legacy power-management plumbing.
