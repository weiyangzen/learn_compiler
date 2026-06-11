# Research: sources/bpf-next/arch/loongarch/kvm/intc/ipi.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/intc/ipi.c`
- Emulates the LoongArch IOCSR-based IPI/mailbox block for guests.
- State lives in `vcpu->arch.ipi_state` with `status`, `en`, `set`, `clear`, and mailbox buffers; `ipi_set()` / `ipi_clear()` update state and inject/deassert `LARCH_INT_IPI`.
- `mail_send()`, `any_send()`, and `send_ipi_data()` implement the different guest-visible send mechanisms, including byte-mask semantics in bits 27..30.
- `kvm_ipi_read/write()` back a KVM IOCSR device; device attrs allow direct register get/set for migration or userspace control.
- Risks/study notes: register accesses assume 4- or 8-byte payloads; the code logs but largely tolerates malformed offsets/lengths; mailbox and status operations are only spinlock-protected per target vCPU.
