# Research: sources/bpf-next/drivers/virt/acrn/irqfd.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/acrn/irqfd.c`
- Purpose: maps an `eventfd` to ACRN MSI injection so userspace or kernel producers can trigger virtual interrupts into a VM.
- Important symbols: `struct hsm_irqfd`, `acrn_irqfd_assign/deassign/config()`, `hsm_irqfd_wakeup()`, `hsm_irqfd_shutdown()`, per-VM `irqfd_wq` and `irqfds` list.
- Dependencies/integration: depends on Linux `eventfd`, `poll`, workqueues, and `acrn_msi_inject()` from the VM code; duplicates are prevented by comparing `eventfd_ctx *`.
- Risks: wakeup callback can queue shutdown asynchronously on `POLLHUP`, so list membership is the lifetime guard; deassign returns success even if no matching irqfd was found; MSI parameters are trusted from `struct acrn_irqfd`.
- Study notes: the key pattern is custom poll waitqueue hookup so eventfd readiness directly drives interrupt injection.
