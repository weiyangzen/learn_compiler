# Research: sources/bpf-next/arch/x86/include/asm/nospec-branch.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/nospec-branch.h`
- Purpose: central x86 branch-speculation mitigation header covering retpoline, return-thunking, RSB stuffing, IBPB/IBRS, VERW-based buffer clearing, call-depth tracking, and helper asm/C macros.
- Key symbols/config: `RET_DEPTH_*`, `__FILL_RETURN_BUFFER`, `CALL_NOSPEC`, `THUNK_TARGET`, `UNTRAIN_RET*`, `CLEAR_CPU_BUFFERS`, mitigation enums, `alternative_msr_write()`, `indirect_branch_prediction_barrier()`, `x86_clear_cpu_buffers()`, many static keys and per-CPU variables.
- Dependencies/integration: deeply integrated with `ALTERNATIVE`, CPUID feature flags, MSR_SPEC_CTRL/PRED_CMD, entry/exit asm, call thunks, CET/IBT, and idle/vmexit paths.
- Risks: extremely sensitive to instruction placement and alternative patching. Many macros are meant to be emitted in exact contexts; misuse can break security or unwindability. Duplicate externs for thunk symbols appear intentional but deserve care when editing.
- Study notes: read in layers: RSB/call-depth comments first, then assembler macros, then C-side helpers/static keys. This file encodes mitigation policy and machine-code templates together.
