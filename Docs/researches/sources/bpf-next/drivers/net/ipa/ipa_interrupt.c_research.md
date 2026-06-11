# Research: sources/bpf-next/drivers/net/ipa/ipa_interrupt.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_interrupt.c`
- Implements the separate IPA IRQ domain: allocates the threaded IRQ, manages per-interrupt enable masks, handles microcontroller and suspend interrupts, and wires runtime-PM-safe interrupt servicing.
- Important symbols: `struct ipa_interrupt` stores global mask and per-endpoint `suspend_enabled` bitmap; `ipa_isr_thread()` powers the device, filters `IPA_IRQ_STTS` by enabled bits, dispatches via `ipa_interrupt_process()`, and clears spurious disabled interrupts; `ipa_interrupt_suspend_enable()/disable()` program `IRQ_SUSPEND_EN` and lazily enable/disable the global `IPA_IRQ_TX_SUSPEND`.
- Risks/study notes: `ipa_interrupt_suspend_control()` uses `__change_bit()` instead of explicit set/clear, so duplicate enable/disable calls could desynchronize software state from hardware; handling is version-sensitive because IPA 3.0 lacks suspend control/clear behavior.
