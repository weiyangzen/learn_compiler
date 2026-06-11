# Research: sources/bpf-next/drivers/usb/serial/keyspan_usa49msg.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/keyspan_usa49msg.h`

- Purpose: wire-format header for USA49W-family four-port devices, including the shared global-control endpoint model.
- Important symbols/configuration: `struct keyspan_usa49_portControlMessage` adds `portNumber`, `enablePort`, and `disablePort`; `struct keyspan_usa49_globalControlMessage` and `struct keyspan_usa49_portStatusMessage` define shared endpoint traffic. RX error bits and line-control constants mirror other Keyspan families.
- Integration role: `keyspan_usa49_send_setup()` populates `keyspan_usa49_portControlMessage`; `usa49_instat_callback()` parses per-port status; `usa49wg_indat_callback()` depends on the documented multiport framing. For 49WG specifically, `keyspan.c` wraps the control struct in a USB control transfer rather than a bulk/global-control endpoint.
- ABI/tooling relevance: this header defines the device-facing payload for both normal 49W devices and 49WG control packets, so field stability matters.
- Risks: multiple transport modes share the same logical control struct, increasing the chance of transport-specific bugs. Status-suppression behavior is only documented in comments, not clearly surfaced in the driver.
- Study notes: this is the best header to read when studying the driver’s “global shared endpoint” design instead of per-port control endpoints.
