# Research: sources/bpf-next/arch/powerpc/kvm/book3s_hv.h

Source group: `group-000829-6baefab7be3b`
Grouped report: `Docs/researches/groups/group-000829-6baefab7be3b_research.md`

## `sources/bpf-next/arch/powerpc/kvm/book3s_hv.h`
- Purpose: shared HV KVM Book3S header for POWER9-era guest state save/restore, PMU switching, timing hooks, and nestedv2-aware register accessors.
- Important symbols/configuration: `struct p9_host_os_sprs` holds host privileged SPR snapshots; `nesting_enabled()` gates nested PMU workaround behavior on `nested_enable && kvm_is_radix(kvm)`; `CONFIG_KVM_BOOK3S_HV_P9_TIMING` turns `accumulate_time/start_timing/end_timing` into real accounting instead of no-ops.
- Accessor design: `__kvmppc_set_msr_hv()` and the `KVMPPC_BOOK3S_HV_VCPU_ACCESSOR*` macros centralize `vcpu->arch` register reads/writes and immediately mark/reload guest-state IDs via `kvmhv_nestedv2_mark_dirty()` / `kvmhv_nestedv2_cached_reload()`.
- Dependencies/integration: tightly coupled to `struct kvm_vcpu`, `struct kvm`, `guest-state-buffer.h`, and nestedv2 GSID numbering; users in later files rely on these helpers to keep L1 shadow state coherent with L0.
- Risks/study notes: direct field writes outside these helpers can bypass nestedv2 dirty tracking; array accessors warn on failed cached reload for per-index GSIDs, so mismatched GSID/index mappings would silently corrupt synchronization.
