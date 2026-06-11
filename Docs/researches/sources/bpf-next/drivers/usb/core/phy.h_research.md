# Research: sources/bpf-next/drivers/usb/core/phy.h

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/phy.h`
- Purpose: public internal header for the roothub-PHY wrapper API.
- Important symbols: forward declaration `struct usb_phy_roothub` and function prototypes for allocation, init/exit, mode/calibration, notify, power, suspend/resume.
- Dependencies: exposes `enum phy_mode` usage to callers without defining the struct layout.
- Integration role: lets other usbcore/HCD code use the wrapper without depending on `phy.c` internals.
- Risks: none in the header itself; semantics are entirely in `phy.c`.
- Study notes: there is no visible destructor API because allocations are devm-managed.
