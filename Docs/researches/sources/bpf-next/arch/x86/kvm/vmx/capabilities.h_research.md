# Research: sources/bpf-next/arch/x86/kvm/vmx/capabilities.h

Source group: `group-000941-6649d61b8488`
Grouped report: `Docs/researches/groups/group-000941-6649d61b8488_research.md`

## `sources/bpf-next/arch/x86/kvm/vmx/capabilities.h`
Purpose: central capability-query header for VMX support in KVM, exposing global configuration state and many inline predicates for checking whether specific VMX controls/features are usable.

Important symbols/configuration:
- Global toggles: `enable_vpid`, `enable_ept`, `enable_unrestricted_guest`, `enable_ept_ad_bits`, `enable_pml`, `flexpriority_enabled`, `pt_mode`.
- `struct nested_vmx_msrs`: cached nested-VMX capability MSR state, mostly split into low/high allowed-bit masks.
- `struct vmcs_config`: cached effective VMX control fields (`pin_based_exec_ctrl`, `cpu_based_exec_ctrl`, secondary/tertiary controls, entry/exit controls, nested MSRs).
- `struct vmx_capability`: cached EPT/VPID capability bitmaps.
- PT mode constants: `PT_MODE_SYSTEM`, `PT_MODE_HOST_GUEST`.
- Many `cpu_has_*` helpers, e.g. `cpu_has_vmx_ept()`, `cpu_has_vmx_apicv()`, `cpu_has_notify_vmexit()`.

Dependencies:
- `<asm/vmx.h>` for VMX control/capability bit definitions.
- KVM x86 headers `lapic.h`, `x86.h`, `pmu.h`, `cpuid.h`.
- External globals such as `kvm_pmu_cap` and `enable_mediated_pmu`.

Integration role:
- Used widely by VMX runtime/setup code to gate VMCS programming, nested virtualization exposure, APICv/EPT/VPID use, Intel PT, PEBS, and TSC scaling support.
- Encapsulates “feature is usable” logic instead of forcing call sites to inspect raw control bits.

Risks:
- These helpers read cached capability state, so initialization order matters.
- Several helpers combine multiple conditions; changing one dependency can silently change higher-level feature enablement.
- `cpu_has_vmx_shadow_vmcs()` depends both on `misc` and secondary controls; missing either breaks nested shadow VMCS support.
- `ept_caps_to_lpage_level()` prefers 1G over 2M; callers must understand that it reports max supported large-page level.

Study notes:
- Separate “control enabled in effective VMCS config” from “hardware advertises capability bitmap”; both exist here.
- APICv, flexpriority, Intel PT, and PEBS are composite features assembled from multiple raw bits and external policy flags.
