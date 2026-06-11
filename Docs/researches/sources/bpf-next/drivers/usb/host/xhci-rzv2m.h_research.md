# Research: sources/bpf-next/drivers/usb/host/xhci-rzv2m.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-rzv2m.h`
- Purpose: optional-interface header for RZ/V2M-specific helpers.
- Important symbols/config: declarations for `xhci_rzv2m_start()` and `xhci_rzv2m_init_quirk()`, with CONFIG-guarded stubs when support is disabled.
- Dependencies: `struct usb_hcd`.
- Integration role: allows `xhci-rcar.c` to reference RZ/V2M hooks without direct build-time conditionals.
- Risks: disabled-config stub returns `-EINVAL` for init, which would fail probe if wired in unexpectedly.
- Study notes: follows the same optional-driver pattern as `xhci-mvebu.h`, but the failure stub is stronger because RZ/V2M init is required for that path.
