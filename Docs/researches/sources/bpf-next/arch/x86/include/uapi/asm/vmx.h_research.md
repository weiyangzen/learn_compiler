# Research: sources/bpf-next/arch/x86/include/uapi/asm/vmx.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/vmx.h`
Purpose: Intel VMX exit-reason UAPI definitions and decode tables. Important symbols: `EXIT_REASON_*`, `VMX_EXIT_REASONS_FAILED_VMENTRY`, `VMX_EXIT_REASONS`, `VMX_ABORT_*`. Dependencies/integration: used by KVM/perf/tracing/userspace decoders needing stable symbolic exit names. Risks/study notes: reason flags and base reasons are separate; tooling should mask/interpret appropriately.
