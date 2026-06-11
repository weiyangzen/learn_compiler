# Research: sources/bpf-next/drivers/phy/phy-airoha-pcie-regs.h

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/phy-airoha-pcie-regs.h`
Register-definition header for the Airoha EN7581 PCIe PHY. It contains:
- CSR-2L analog/PLL/RX/TX register offsets and masks.
- PMA register offsets and masks for reset, calibration, SSC, force-mode controls, and frequency detection.
- DTIME and RX-AEQ timing block registers.

Dependencies are kernel bit macros only; the header is consumed by `phy-airoha-pcie.c`. Integration role is hardware ABI description for a large MMIO-only PHY init sequence. Risks:
- The file is dense and typo-prone; e.g. mixed-case names like `CSR_2L_PXP_txpll_KBAND_KS`.
- There is no type safety; all semantics are encoded in raw offsets and masks.
- Many “FORCE” bits imply override paths that can leave hardware in non-default states if cleanup is incomplete.
Study notes: categorize the constants by block (`CSR_2L`, `PMA`, `DTIME`, `RX AEQ`) before reading the driver.
