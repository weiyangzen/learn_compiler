# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/interrupt.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/interrupt.c`
- IRQ subsystem for both legacy DMA and enhanced DMA (EDMA), supporting single INTx/MSI and triple-MSI layouts.
- Key pieces are the masking/unmasking helpers, `wil6210_hardirq()` for pseudo-cause dispatch, per-source handlers (`wil6210_irq_rx`, `wil6210_irq_tx`, `wil6210_irq_misc`, plus EDMA variants), and threaded misc handling in `wil6210_irq_misc_thread()`.
- Depends on register layouts in `wil6210.h`, NAPI instances from `netdev.c`, `txrx_ops` selection from `main.c`, WMI receive path, firmware recovery logic, HALP synchronization, and tracepoints.
- Integration role is central event delivery: hard IRQs clear source ICRs, schedule NAPI for TX/RX completion, cache mailbox readiness, and escalate firmware crashes to recovery.
- Risks: ordering is delicate. Pseudo interrupt masking, real-source masking, and threaded misc follow a strict sequence; mistakes can lose interrupts or re-enable too early. `wil->isr_misc` is shared state between hard/threaded contexts.
- Study notes: `wil_configure_interrupt_moderation()` programs legacy DMA thresholds; `wil_configure_interrupt_moderation_edma()` programs EDMA-specific generators. `CONFIG_WIL6210_ISR_COR` flips clear-on-read vs write-1-to-clear semantics.
