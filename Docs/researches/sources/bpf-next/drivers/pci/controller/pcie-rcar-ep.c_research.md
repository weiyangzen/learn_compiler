# Research: sources/bpf-next/drivers/pci/controller/pcie-rcar-ep.c

Source group: `group-002952-23ac3cb66154`
Grouped report: `Docs/researches/groups/group-002952-23ac3cb66154_research.md`

## `sources/bpf-next/drivers/pci/controller/pcie-rcar-ep.c`
- Purpose: Renesas R-Car PCIe endpoint controller driver implementing the `pci_epc_ops` interface: config header programming, BAR/inbound mapping, outbound window mapping, MSI/INTx raising, and endpoint start/stop.
- Important symbols/configuration: `struct rcar_pcie_endpoint` embeds common `struct rcar_pcie` plus outbound window state, inbound BAR-to-ATU mapping, and function limits. `rcar_pcie_ep_hw_init()` switches hardware to endpoint mode and rewrites core PCIe capabilities to endpoint form. Fixed EPC features reserve BAR1/3/5 implicitly by making BAR0/2/4 fixed 64-bit windows.
- Dependencies: Shared helper layer in `pcie-rcar.[ch]`, runtime PM, endpoint controller core (`pci_epc`, `pci_epf_header`, `pci_epc_multi_mem_init`), platform resources named `memory%u`.
- Integration role: Creates an EPC device, initializes outbound memory windows from platform resources, allocates inbound/outbound bookkeeping, then exposes endpoint services to endpoint functions through `rcar_pcie_epc_ops`.
- Risks: `rcar_pcie_ep_clear_bar()` calls `rcar_pcie_set_inbound(..., bar, false)` rather than using `atu_index`; that is easy to question because set-path uses `idx = ep->bar_to_atu[bar]`. Outbound mapping requires exact match of `phys_base` in `rcar_pcie_ep_get_window()`, so partial/sub-window mapping support is intentionally narrow.
- Study notes: Read this together with `pcie-rcar.c` and `pcie-rcar.h`; the endpoint driver is mostly policy/state management over shared inbound/outbound programming primitives.
