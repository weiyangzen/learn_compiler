# Research: sources/bpf-next/drivers/pci/controller/dwc/pci-imx6.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pci-imx6.c`
- Purpose: large multi-generation NXP/Freescale i.MX DesignWare glue driver supporting many RC/EP variants from i.MX6 through i.MX95, with extensive PHY/reset/clock/syscon quirks.
- Important symbols/configuration:
  - `enum imx_pcie_variants` plus `struct imx_pcie_drvdata` encode per-SoC behavior: mode, flags, DBI length limit, GPR offsets/masks, feature tables, and function hooks.
  - Flags drive behavior such as custom PHY programming, speed-change workaround, suspend quirks, 64-bit support, LUT support, MSI preservation, and address fixup.
  - `struct imx_pcie` aggregates DesignWare core pointer, resets, clocks, optional generic PHY, regulators, syscon/regmap, LUT shadow state, controller ID, and DT-derived TX tuning.
- Dependencies:
  - Heavy reliance on syscon/regmap GPR blocks, reset controllers, regulators, generic PHY framework, runtime PM/power domains, and DWC host/EP helpers.
  - ARM-only abort hook path via `hook_fault_code()` for platforms that raise external aborts on bad config cycles.
- Integration role:
  - Common host init sequences power/reset clocks/PHY, configure RC/EP type, manage PERST#, and hand off to DesignWare host or endpoint framework.
  - Variant tables in `drvdata[]` are the central integration map from DT compatible to hardware-specific callbacks.
  - i.MX95 adds LUT management for stream IDs and bridge callbacks `enable_device`/`disable_device`.
- Risks:
  - Very broad variant matrix makes flag/callback combinations easy to misread; behavior is data-driven rather than localized.
  - `imx_pcie_start_link()` returns success even after speed-change failure, only resetting PHY and logging; higher layers may not see a hard failure.
  - Some helper calls in EP init path (`imx_pcie_host_init(pp)`) ignore return codes.
  - Suspend/resume behavior differs substantially for `BROKEN_SUSPEND` variants and can rebuild RC state manually, including MSI/LUT restore.
- Study notes:
  - Understand this file through `drvdata[]` first; most conditionals key off flags and hooks there.
  - LUT functions are i.MX95-specific and bridge DWC PCIe, IOMMU, and MSI stream-ID plumbing.
  - The file mixes legacy non-memory-mapped PHY register protocol, generic PHY use, and serdes-regmap use depending on SoC.
