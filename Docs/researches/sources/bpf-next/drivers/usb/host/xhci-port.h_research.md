# Research: sources/bpf-next/drivers/usb/host/xhci-port.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-port.h`
- Purpose: register/bitfield definitions for xHCI port status/control and related per-port protocol registers.
- Important symbols/config: `PORT_*` status/change/wakeup bits, link state constants (`XDEV_*`), speed encodings, LPM timeout macros, USB2 PORTPMSC fields, USB3 PORTLI helpers, and constants like `XHCI_L1_TIMEOUT` and `XHCI_PORT_POLLING_LFPS_TIME`.
- Dependencies: none beyond standard bit operations and xHCI register semantics.
- Integration role: shared low-level vocabulary used throughout hub, ring, and PM code when interpreting or updating `PORTSC`/port protocol registers.
- Risks: these macros are semantically dense; mixing slot-context speed constants with port-status speed constants or using write-sensitive bits naively can cause subtle bugs.
- Study notes: `PORT_CHANGE_MASK`, `PORT_PLS_MASK`, and wakeup bits are especially central when reading suspend/resume and port-event code.
