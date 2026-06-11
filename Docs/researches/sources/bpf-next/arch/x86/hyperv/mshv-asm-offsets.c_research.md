# Research: sources/bpf-next/arch/x86/hyperv/mshv-asm-offsets.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/mshv-asm-offsets.c`
- Purpose: generates C-to-assembly offset constants for VTL context-switch assembly.
- Important symbols/config: `OFFSET(MSHV_VTL_CPU_CONTEXT_*, mshv_vtl_cpu_context, ...)` inside `common()`, guarded by `CONFIG_HYPERV_VTL_MODE`.
- Dependencies/integration: built into `mshv-asm-offsets.h`, consumed by `mshv_vtl_asm.S`.
- Risks/study notes: only a subset of fields is emitted; assembly and C struct layout must stay aligned.
