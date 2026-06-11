# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_mhccif.c`
- Purpose: MHCCIF interrupt controller handling between host and modem. Sets up threaded IRQ callbacks, masks/unmasks software interrupt bits, clears interrupt levels, and triggers host-to-device software interrupts.
- Important symbols: `D2H_INT_SR_ACK` aggregate ack mask; `t7xx_mhccif_isr_thread()` handles PM-related completions and delegates modem events to `t7xx_pci_mhccif_isr()`; `t7xx_mhccif_h2d_swint_trigger()` writes `REG_RC2EP_SW_BSY` and `REG_RC2EP_SW_TCHNUM`.
- Dependencies/integration: Tied to PCIe MAC interrupt control (`t7xx_pcie_mac_*`), PM completions stored in `struct t7xx_pci_dev`, and higher-level modem event handling in `t7xx_modem_ops.c`.
- Risks/study notes: Ordering matters: the code explicitly clears L2 then L1 and re-reads status to flush writes. ASPM low-power registers are manipulated in the ISR thread, so this file is part of the PM critical path, not just event delivery.
