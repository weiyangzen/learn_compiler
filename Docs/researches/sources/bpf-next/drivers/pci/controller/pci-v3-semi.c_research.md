# Research: sources/bpf-next/drivers/pci/controller/pci-v3-semi.c

Source group: `group-002950-68bdbbe347b6`
Grouped report: `Docs/researches/groups/group-002950-68bdbbe347b6_research.md`

## `sources/bpf-next/drivers/pci/controller/pci-v3-semi.c`
Driver for the V3 Semiconductor local-bus-to-PCI bridge as used on systems like ARM Integrator/AP. It programs a small number of overlapping local-bus windows and temporarily steals one window for PCI config cycles.

Important symbols/configuration: `struct v3_pci` tracks controller/register mappings plus cached memory aperture addresses. `v3_map_bus()` expands non-prefetchable window 0 to 512 MB, repurposes window 1 for config space, then `v3_unmap_bus()` restores normal mappings after each config access. `v3_pci_setup_resource()` configures outbound local-bus windows for MEM/IO; `v3_pci_parse_map_dma_ranges()` configures inbound PCI-to-host DMA apertures; `v3_irq()` logs/clears bridge and local-bus errors.

Dependencies/integration: depends on host bridge window lists, DT `dma-ranges`, optional Integrator syscon integration, clock enablement, and standard host probing. It uses direct register programming rather than generic ECAM/map-bus abstractions.

Risks: correctness depends on overlapping-window priority behavior documented in comments; config accesses are stateful and restore mappings afterward, so concurrent assumptions would be fragile; resource sizes are rigidly validated, especially 256 MB outbound windows and 16 MB config space. Integrator-specific reset/mailbox logic is special-case hardware knowledge.

Study notes: the long comment block is essential. Understand the temporary remap trick first; everything else is conventional resource programming around that limitation.
