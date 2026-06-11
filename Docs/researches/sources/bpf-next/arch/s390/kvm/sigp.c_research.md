# Research: sources/bpf-next/arch/s390/kvm/sigp.c

Source group: `group-000873-bb6fb12a00f1`
Grouped report: `Docs/researches/groups/group-000873-bb6fb12a00f1_research.md`

## `sources/bpf-next/arch/s390/kvm/sigp.c`
- Purpose: handles SIGP inter-CPU communication instructions and SIGP partial-execution intercepts for s390 guests.
- Important symbols: order-specific helpers such as `__sigp_sense`, `__sigp_external_call`, `__sigp_stop`, `__sigp_stop_and_store_status`, `__sigp_set_prefix`, `__sigp_store_status_at_addr`, `__sigp_sense_running`, and preparation stubs that intentionally defer start/reset/unknown orders to userspace. Main entry points: `kvm_s390_handle_sigp` and `kvm_s390_handle_sigp_pei`.
- Dependencies: KVM interrupt injection helpers, `kvm_get_vcpu_by_id`, CPU flag helpers from `kvm-s390.h`, guest memory/status storage functions, tracepoints, and userspace-policy bits like `kvm->arch.user_sigp`.
- Integration role: translates SIGP architectural orders into local IRQ injections, status-code writes in guest registers, or userspace exits. It also enforces busy semantics when stop/restart requests are outstanding so later orders cannot observe transient state incorrectly.
- Risks: correctness depends on architectural condition codes and status-word encoding, not just return values. Busy handling is subtle and intentionally lock-light for some checks. Some orders are partly in-kernel and partly userspace-mediated depending on `user_sigp`.
- Study notes: the main split is “safe/simple orders handled in kernel” versus “orders requiring higher-level orchestration handled in userspace.” Follow `handle_sigp_dst()` for that boundary.
