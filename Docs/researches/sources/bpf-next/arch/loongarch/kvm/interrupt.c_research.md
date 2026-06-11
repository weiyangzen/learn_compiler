# Research: sources/bpf-next/arch/loongarch/kvm/interrupt.c

Source group: `group-000750-6755fb810f45`
Grouped report: `Docs/researches/groups/group-000750-6755fb810f45_research.md`

## `sources/bpf-next/arch/loongarch/kvm/interrupt.c`
- Handles delivery and clearing of guest interrupts/exceptions from KVM-maintained pending bitmaps into guest-visible CSRs.
- `priority_to_irq[]` maps internal priority indices to guest CSR interrupt bits; `kvm_irq_deliver()` / `kvm_irq_clear()` update `ESTAT` or `GINTC`, with special handling for timer inversion and message interrupts.
- `kvm_deliver_intr()` drains `irq_clear` then `irq_pending`; `kvm_pending_timer()` is a simple bitmap test.
- `_kvm_deliver_exception()` writes `BADV`, `BADI`, `PRMD`, `CRMD`, `ERA`, `ESTAT`, and computes vector offset from `EENTRY` plus `ECFG.VS`.
- Study note: comments clarify that only a small exception subset is software-injected; most guest exceptions are expected to arise directly in guest mode hardware execution.
