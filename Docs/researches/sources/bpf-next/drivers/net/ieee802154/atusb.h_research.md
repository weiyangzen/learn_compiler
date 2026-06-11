# Research: sources/bpf-next/drivers/net/ieee802154/atusb.h

Source group: `group-002682-d96e57826743`
Grouped report: `Docs/researches/groups/group-002682-d96e57826743_research.md`

## `sources/bpf-next/drivers/net/ieee802154/atusb.h`
- Purpose: shared host/firmware protocol definition for ATUSB control requests and hardware type identifiers.
- Important symbols/config: vendor/product IDs; `enum atusb_requests` request codes; hardware type enum (`ATUSB_HW_TYPE_*`); request direction macros `ATUSB_REQ_FROM_DEV` / `ATUSB_REQ_TO_DEV`; large protocol comment documenting request semantics.
- Dependencies/integration: included by the kernel driver and intended to stay identical to the firmware-side header. It defines the USB control-plane ABI between host and dongle firmware.
- Risks: ABI drift is the main risk; the header explicitly states it must match firmware. Any request-code or payload-layout mismatch will break runtime behavior without compile-time detection.
- Study notes: read this first when analyzing `atusb.c`; it explains almost every control transfer the driver issues.
