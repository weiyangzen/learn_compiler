# Research: sources/bpf-next/drivers/char/xillybus/xillybus_pcie.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus_pcie.c`
- Purpose: PCIe transport wrapper for the shared Xillybus core.
- Important symbols/config: probes vendor/device IDs from Xilinx/Altera/Actel/Lattice using the common device ID `0xebeb`; enables BAR0 MMIO, bus mastering, MSI, and chooses 32-bit DMA when possible before 64-bit DAC.
- Dependencies/integration: delegates runtime behavior to the shared endpoint/core code after transport bring-up.
- Risks/study notes: requires MSI and has no INTx fallback; explicitly disables `PCIE_LINK_STATE_L0S` due to packet-drop issues; BAR0 must be memory-backed.
