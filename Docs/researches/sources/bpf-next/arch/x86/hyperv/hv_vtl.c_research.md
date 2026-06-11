# Research: sources/bpf-next/arch/x86/hyperv/hv_vtl.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/hv_vtl.c`
- Purpose: Hyper-V VTL-mode support, including VTL-specific platform init, AP bring-up in VTL2, and return transitions between VTLs.
- Important symbols/config: `hv_vtl_init_platform()`, `hv_vtl_early_init()`, `hv_vtl_bringup_vcpu()`, `hv_vtl_wakeup_secondary_cpu()`, `mshv_vtl_return_call_init()`, `mshv_vtl_return_call()`, and static call `__mshv_vtl_return_hypercall`.
- Dependencies/integration: uses Hyper-V VTL hypercalls (`HVCALL_ENABLE_VP_VTL`, `HVCALL_START_VP`), boot/APIC hooks, FPU save/restore, generated assembly offsets, and `mshv_vtl_asm.S`.
- Risks/study notes: VTL mode disables or no-ops large parts of normal x86 firmware/legacy initialization. XSAVE is explicitly unsupported and causes panic if enabled. AP bring-up constructs a synthetic 64-bit CPU context instead of using the normal SIPI/real-mode path.
