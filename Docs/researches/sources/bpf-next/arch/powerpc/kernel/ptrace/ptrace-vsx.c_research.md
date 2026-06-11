# Research: sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-vsx.c

Source group: `group-000823-18e1fed1feaa`
Grouped report: `Docs/researches/groups/group-000823-18e1fed1feaa_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ptrace/ptrace-vsx.c`
Purpose: FPR and VSX regset support when VSX is enabled.

Important symbols/configuration: `fpr_get()`/`fpr_set()` copy via a temporary 33-entry buffer because FPR state is intertwined with VSX storage; `vsr_active()` depends on `used_vsr`; `vsr_get()`/`vsr_set()` expose only the lower 32 VSX registers’ low 64-bit halves, expecting callers to combine FPR and VMX state for the full picture.

Dependencies/integration: selected instead of `ptrace-novsx.c`; uses `flush_tmregs_to_thread()`, `flush_fp_to_thread()`, `flush_altivec_to_thread()`, and `flush_vsx_to_thread()` to normalize live state before access.

Risks: partial VSX ABI is non-obvious; callers need multiple regsets for complete state. The temporary-buffer copy model is safer than struct aliasing but easier to desynchronize from layout expectations.

Study notes: the leading comment is literal: VSX regset alone is incomplete.
