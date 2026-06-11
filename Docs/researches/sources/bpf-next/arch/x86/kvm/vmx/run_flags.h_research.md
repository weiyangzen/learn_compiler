# Research: sources/bpf-next/arch/x86/kvm/vmx/run_flags.h

Source group: `group-000943-746cf84549c4`
Grouped report: `Docs/researches/groups/group-000943-746cf84549c4_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/run_flags.h`
- Purpose: defines bit flags consumed by the VMX vmentry assembly path.
- Important symbols: `VMX_RUN_VMRESUME`, `VMX_RUN_SAVE_SPEC_CTRL`, `VMX_RUN_CLEAR_CPU_BUFFERS_FOR_MMIO`.
- Dependencies/config: relies on `BIT()` from kernel headers included indirectly by users.
- Integration role: ABI between C-side run preparation and `vmenter.S`.
- Risks: these bits are consumed in assembly by stack offsets and tests, so changes require tight synchronization with `vmenter.S`.
- Study notes: read alongside `__vmx_vcpu_run` in `vmenter.S`.
