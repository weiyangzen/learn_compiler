# Research: sources/bpf-next/drivers/pci/controller/pcie-altera.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-altera.c`
Altera/Intel FPGA PCIe root-port host driver spanning multiple hardware generations. Older generations tunnel config cycles as crafted TLPs through CRA registers; newer ones can access root-port/endpoint config space via mapped HIP register windows.

Important symbols/configuration: `struct altera_pcie_data`/`struct altera_pcie_ops` define the per-generation behavior matrix, including TLP format codes, cap offsets, link-status method, config-access methods, and ISR flavor. Core paths are `_altera_pcie_cfg_{read,write}()` with root-port vs endpoint split, TLP packet helpers (`get_tlp_header()`, `tlp_cfg_dword_*`, `tlp_*packet`), link retraining in `altera_pcie_retrain()`, and INTx domain/chained IRQ handling in `altera_pcie_isr()` or `aglx_isr()`.

Dependencies/integration: depends on DT-matched per-generation data tables, PCI host bridge core, irqdomain/chained IRQ APIs, and platform resources `Cra` plus `Hip` for v2/v3. It creates an INTx domain only; MSI is handled by the separate `pcie-altera-msi.c` driver.

Risks: root bus number is mutable and updated when `PCI_PRIMARY_BUS` changes, so config-routing logic depends on software keeping that consistent. TLP-based config access has retry/timeout sensitivity and relies on correct SOP/EOP framing. BAR0 on the RC is hidden because it backs DMA/MSI routing, so enumeration must not size it. v3 interrupt handling is AER-centric rather than generic INTx status scanning.

Study notes: first identify the generation from `of_match`, then read only the corresponding ops/data path. The split between “TLP-synthesized config cycles” for v1/v2 and “direct local/targeted config window” for v3 is the major architectural distinction.
