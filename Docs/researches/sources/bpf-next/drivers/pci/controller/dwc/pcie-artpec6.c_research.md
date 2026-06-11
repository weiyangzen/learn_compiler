# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-artpec6.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-artpec6.c`
- Purpose: Axis ARTPEC6/7 DesignWare glue driver supporting both RC and EP modes, with syscon-backed core/PHY control and variant-specific PHY bring-up logic.
- Important symbols/configuration:
  - `struct artpec6_pcie` stores DWC pointer, syscon regmap, PHY MMIO base, variant, and selected RC/EP mode.
  - `PCIECFG`, `PCIESTAT`, `NOCCFG`, and PHY status registers implement clocking, reset, reference-clock choice, LTSSM, and PHY readiness.
  - OF match data selects `ARTPEC6` vs `ARTPEC7` and RC vs EP mode.
- Dependencies:
  - DWC host/EP frameworks, syscon phandle `axis,syscon-pcie`, and MMIO resources named `"phy"`.
- Integration role:
  - Common `dw_pcie_ops` provide address fixup and LTSSM control.
  - Host and EP init both assert/deassert core reset, initialize PHY, and wait for variant-specific PHY readiness.
  - EP mode disables device-type bits, exposes MSI-only interrupt raising, and supports linkup notifications.
- Risks:
  - `cpu_addr_fixup()` depends on current mode and subtracts `cfg0_base` or `phys_base`; wrong mode or uninitialized bases would corrupt ATU addressing.
  - PHY wait loops only log on timeout; they do not fail initialization.
  - EP cannot raise INTx by design and returns `-EINVAL`.
- Study notes: ARTPEC7 differs materially in PHY readiness logic and reference-clock selection; do not treat it as a cosmetic variant.
