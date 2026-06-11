# Research: sources/bpf-next/drivers/ptp/ptp_kvm_x86.c

Source group: `group-003114-781d9e508c8a`
Grouped report: `Docs/researches/groups/group-003114-781d9e508c8a_research.md`

## `sources/bpf-next/drivers/ptp/ptp_kvm_x86.c`
- Purpose: x86 implementation of the KVM virtual PTP backend using the `KVM_HC_CLOCK_PAIRING` hypercall and pvclock/TSC conversion.
- Important symbols/config: `clock_pair_gpa`, `clock_pair`/`clock_pair_glbl`, encrypted-guest handling via `set_memory_decrypted()/set_memory_encrypted()`, and `kvm_arch_ptp_get_crosststamp()` which pairs host wallclock with guest pvclock cycles.
- Dependencies: KVM paravirt detection, pvclock/TSC helpers, confidential-computing memory encryption APIs, and the hypercall ABI constants.
- Integration role: provides init/exit/gettime/crosststamp functions consumed by `ptp_kvm_common.c`.
- Risks: correctness depends on pvclock version stability around the hypercall; encrypted guests need explicit decrypted shared memory; failure to obtain pvti CPU0 or unsupported hypercall disables the feature cleanly.
- Study notes: `kvm_arch_ptp_get_crosststamp()` loops on `pvclock_read_retry()` because the returned host TSC is only meaningful if pvclock conversion parameters stay unchanged.
