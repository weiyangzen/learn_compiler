# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/pci.h

Source group: `group-002724-4529bb256139`
Grouped report: `Docs/researches/groups/group-002724-4529bb256139_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/pci.h`
- Purpose: PCI-side public definitions for ath10k, including shared firmware ABI structs, PCI private state, constants, and exported helpers.
- Important ABI: `struct pcie_state` is explicitly shared with firmware and contains target addresses for pipe config and service map plus MSI and power-management/config flag fields. `PCIE_CONFIG_FLAG_ENABLE_L1` is the visible config bit manipulated during init.
- Important state: `struct ath10k_pci` holds BAR mapping, IRQ mode, CE pipe array, CE diag pipe, dump work, power-save bookkeeping, per-chip reset/address conversion hooks, and dynamically duplicated CE/service-map config arrays.
- Important limits/constants: `DIAG_TRANSFER_LIMIT` here is 2048 for PCI diag ops, plus wake/sleep timing constants, retry timing, BAR number, and diagnostic CE polling timeouts.
- Dependencies: `hw.h`, `ce.h`, `ahb.h`, Linux irq/mutex infrastructure; private structure assumes `CE_COUNT_MAX` and other ath10k-wide constants.
- Integration role: this header is the bus-private contract used across PCI implementation and related CE/HIF/core code.
- Risks/study notes: the shared `pcie_state` layout is firmware ABI and must stay binary-stable; note the separate `DIAG_TRANSFER_LIMIT` value here versus the larger local define in `pci.c`, which is easy to overlook during maintenance.
