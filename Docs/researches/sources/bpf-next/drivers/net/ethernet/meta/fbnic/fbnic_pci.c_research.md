# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_pci.c

Source group: `group-002586-cac561405554`
Grouped report: `Docs/researches/groups/group-002586-cac561405554_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_pci.c`
- Purpose: top-level PCI driver: probe/remove, PM suspend/resume, AER recovery, CSR access wrappers, service task scheduling, and failure-mode handling.
- Important symbols/config: `fbnic_rd32()/fbnic_fw_rd32()` treat all-ones MMIO reads as device loss and null out CSR bases; `fbnic_probe()` initializes devlink, IRQs, MAC, firmware mailbox/logging, stats, hwmon, MDIO, netdev, and PTP; service task polls stats, pause-storm state, FW heartbeat, BMC RPC, and NAPI depletion.
- Dependencies/integration: central coordinator for all subsystems in this subset; PM/AER paths reuse `__fbnic_open()`, `fbnic_up()`, queue reset, mailbox setup, and MAC reinit.
- Risks/study notes: probe intentionally returns success in “init failure mode” after partial failures so devlink remains available for recovery/firmware update; MMIO loss handling detaches the netdev and waits for reset instead of continuing unsafe access.
