# Research: sources/bpf-next/drivers/phy/phy-airoha-pcie.c

Source group: `group-002979-dc1cfa4d3d8e`
Grouped report: `Docs/researches/groups/group-002979-dc1cfa4d3d8e_research.md`

## `sources/bpf-next/drivers/phy/phy-airoha-pcie.c`
Large MMIO-sequenced PCIe PHY initialization driver for Airoha EN7581. It programs two lanes (`pma0`, `pma1`) plus shared analog CSR space and auxiliary timing blocks.

Important symbols:
- `struct airoha_pcie_phy`: mapped bases for `csr_2l`, `pma0`, `pma1`, `p0_xr_dtime`, `p1_xr_dtime`, `rx_aeq`.
- Low-level helpers `airoha_phy_{clear,set,update}_bits()` and `airoha_phy_update_field()`.
- High-level init stages:
  - `airoha_pcie_phy_init_default()`
  - `airoha_pcie_phy_init_clk_out()`
  - `airoha_pcie_phy_init_csr_2l()`
  - `airoha_pcie_phy_init_rx()`
  - `airoha_pcie_phy_init_jcpll()`
  - `airoha_pcie_phy_txpll()`
  - `airoha_pcie_phy_init_ssc_jcpll()`
  - signal-detect setup for both lanes
  - `airoha_pcie_phy_set_rxflow()`, `_set_pr()`, `_set_txflow()`, `_set_rx_mode()`
  - `airoha_pcie_phy_load_kflow()`
- Firmware-like pre-calibration loops:
  - `airoha_phy_init_lane0_rx_fw_pre_calib()`
  - `airoha_phy_init_lane1_rx_fw_pre_calib()`

Dependencies:
- Pure MMIO resources from DT by name.
- Generic PHY framework.
- Kernel bitfield helpers and sleep/delay primitives.

Integration role:
- Consumer-facing interface is minimal: `.init` runs the full hardware bring-up, `.exit` partially unwinds resets/SSC.
- The driver is effectively a serialized recipe for analog tuning, SSC, TXPLL/JCPLL setup, Rx signal detect, and FLL/K-flow calibration.

Risks:
- Heavy reliance on magic numbers and fixed delays; there is almost no runtime validation beyond a few lock polling loops.
- Initialization mutates a large number of force/override bits across both PMA blocks; partial failure handling is absent.
- `.exit` does not symmetrically undo all force-mode programming from `.init`.
- Read-modify-write helpers operate directly on MMIO with no locking, assuming single-threaded PHY control.

Study notes: treat this as a scripted hardware cookbook, not a policy driver. The clearest way to study it is by phase order inside `airoha_pcie_phy_init()`, then drilling into the two pre-calibration loops because they contain the only substantial feedback logic.
