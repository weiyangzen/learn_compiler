# Research: sources/bpf-next/drivers/usb/host/xhci-plat.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-plat.h`
- Purpose: declaration of platform-private quirk descriptor and shared platform glue entry points.
- Important symbols/config: `struct xhci_plat_priv` fields for firmware name, quirk bitmask, suspend/resume hooks, `power_lost`, and `sideband_at_suspend`; accessor macros `hcd_to_xhci_priv()` and `xhci_to_priv()`.
- Dependencies: generic xHCI `priv` storage model, platform/USB core types.
- Integration role: defines the contract between SoC-specific wrappers like Renesas and the generic platform glue.
- Risks: `priv` layout is ABI-like within the driver family; incorrect `extra_priv_size` or misuse of callbacks would corrupt state.
- Study notes: this is the main extension point for non-PCI xHCI implementations in this subset.
