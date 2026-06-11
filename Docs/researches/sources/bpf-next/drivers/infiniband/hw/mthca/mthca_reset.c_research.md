# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_reset.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_reset.c`
- Purpose: performs low-level HCA reset and restores PCI/bridge configuration state afterward.
- Important symbols: `mthca_reset()`, reset register constants `MTHCA_RESET_OFFSET` / `MTHCA_RESET_VALUE`, config save/restore loops, bridge discovery for non-PCIe devices.
- Dependencies: PCI config APIs, optional bridge device handling, BAR0 reset register access via `ioremap`, and capability restore through PCI-X / PCIe helpers.
- Integration role: recovery/bring-up utility for catastrophic reset paths, especially on older Tavor-style hardware that may sit behind a bridge.
- Risks: inherently fragile: assumes device-specific bridge relationship (`device + 2`), skips config dwords 22/23 intentionally, waits for device resurrection with fixed timing, and restores only 256 bytes of config space even though the comment questions full PCIe header restoration.
- Study notes: Tavor bridge restoration includes PCI-X split transaction registers before restoring standard config header, showing hardware sensitivity to transaction-layer state.
