# Research: sources/bpf-next/drivers/pci/controller/dwc/pcie-andes-qilai.c

Source group: `group-002946-f2a42675778a`
Grouped report: `Docs/researches/groups/group-002946-f2a42675778a_research.md`

## `sources/bpf-next/drivers/pci/controller/dwc/pcie-andes-qilai.c`
- Purpose: Andes QiLai host-only glue driver with minimal LTSSM/link handling plus post-init cache coherency programming for the platform’s IO coherence port.
- Important symbols/configuration:
  - `struct qilai_pcie` embeds `struct dw_pcie` and a separate APB base.
  - APB registers control MSI enable, LTSSM enable, and link-up status.
  - `qilai_pcie_iocp_cache_setup()` rewrites `PCIE_LOGIC_COHERENCY_CONTROL3` fields so PCIe master traffic uses write-back/read-write-allocate cache attributes.
- Dependencies:
  - DWC host init and DBI read/write helpers.
  - Runtime PM is enabled with `pm_runtime_no_callbacks()`, indicating the device is treated as already active without custom suspend/resume behavior here.
- Integration role:
  - Host init enables MSI at the APB side.
  - Host post-init programs coherent cache policy after generic RC initialization.
  - `dw_pcie_cap_set(&pcie->pci, REQ_RES)` requests resources/capability handling from the DWC core.
- Risks:
  - Very thin glue; no explicit error recovery, suspend logic, or interrupt demux beyond MSI enable.
  - Link detection uses `FIELD_GET()` on single-bit masks, which works but is atypical and worth checking when comparing with other drivers.
- Study notes: platform-specific value is mostly in coherency attribute programming, not in reset or interrupt complexity.
