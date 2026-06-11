# Research: sources/bpf-next/arch/arm64/kvm/hypercalls.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hypercalls.c`
- Purpose: handles guest SMCCC/PSCI/KVM vendor hypercalls and exposes firmware-register configuration for those features.
- Important symbols: `kvm_smccc_call_handler()` dispatches trapped calls; `kvm_ptp_get_time()` implements KVM PTP hypercall payload; `kvm_smccc_filter_*()` manages per-VM function-range filters via maple tree; `kvm_arm_get_fw_reg()` / `kvm_arm_set_fw_reg()` expose feature/bitmap registers to userspace.
- Feature policy: default allowlist covers SMCCC version, arch features, and PSCI ranges; bitmap-gated features cover TRNG, PV time, KVM vendor calls, and PTP. Filter actions can override with handle/deny/forward-to-user.
- Userspace integration: `kvm_prepare_hypercall_exit()` builds `KVM_EXIT_HYPERCALL`; `kvm_vm_smccc_set_attr()` handles `KVM_ARM_VM_SMCCC_FILTER`; firmware register bitmaps and workaround levels are configurable before first run, with `-EBUSY` after launch.
- Dependencies: SMCCC macros/helpers, PSCI/TRNG backends, maple tree API, KVM feature probing (`kvm_has_feat()`), and spectre mitigation state queries.
- Integration role: this is the control plane for guest-visible firmware services and for VMM policy over which SMCCC functions are handled in-kernel versus denied or forwarded.
- Risks: filter precedence over bitmap policy is deliberate and security-sensitive; reserved architectural SMCCC ranges are forcibly handled to prevent userspace from lying about mitigation state.
- Study notes: the file is split cleanly into runtime call handling and userspace-visible feature/filter configuration. The workaround-level encoding logic matters for ABI compatibility.
