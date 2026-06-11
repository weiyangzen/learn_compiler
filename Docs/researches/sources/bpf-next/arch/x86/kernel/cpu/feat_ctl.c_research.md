# Research: sources/bpf-next/arch/x86/kernel/cpu/feat_ctl.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/feat_ctl.c`
- Purpose: initializes `MSR_IA32_FEAT_CTL` handling for VMX/SGX, including BIOS-lock interactions, kernel policy for enabling bits, and post-init CPU capability cleanup.
- Important symbols: `init_ia32_feat_ctl()` is the entry point; `nosgx()` clears `X86_FEATURE_SGX` via `early_param("nosgx", ...)`; `init_vmx_capabilities()` populates `cpuinfo_x86::vmx_capability[]` and synthetic cpufeatures when `CONFIG_X86_VMX_FEATURE_NAMES` is enabled.
- Dependencies/config: relies on MSR accessors (`rdmsrq_safe`, `wrmsrq`, `rdmsr_safe`), VMX/SGX feature bits, `CONFIG_KVM_INTEL`, `CONFIG_X86_SGX`, `CONFIG_X86_SGX_KVM`, `CONFIG_X86_VMX_FEATURE_NAMES`, and `tboot_enabled()` for TXT-aware VMX policy.
- Integration role: runs during Intel CPU init (`init_intel()` calls it) and determines whether later KVM SGX/VMX paths can exist at all; also preserves `/proc/cpuinfo` ABI by setting legacy synthetic features like `X86_FEATURE_EPT`, `X86_FEATURE_VPID`.
- Risks/study notes: code deliberately ignores BIOS-unlocked MSR contents and rewrites a minimal safe policy; VMX may be architecturally present but cleared if FEAT_CTL disables it; SGX driver support and SGX virtualization are split, so `X86_FEATURE_SGX` and `X86_FEATURE_SGX_LC` can diverge after BIOS checks.
