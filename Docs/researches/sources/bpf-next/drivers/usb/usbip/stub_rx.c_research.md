# Research: sources/bpf-next/drivers/usb/usbip/stub_rx.c

Source group: `group-003466-0a7c709ecda3`
Grouped report: `Docs/researches/groups/group-003466-0a7c709ecda3_research.md`

## `sources/bpf-next/drivers/usb/usbip/stub_rx.c`
- Purpose: server-side receive path for USB/IP submit/unlink PDUs, translating network requests into local URBs on physical USB devices.
- Important symbols: request classifiers/tweakers (`is_clear_halt_cmd`, `tweak_set_interface_cmd`, etc.), `stub_recv_cmd_submit()`, `stub_recv_cmd_unlink()`, `get_pipe()`, `masking_bogus_flags()`.
- Dependencies: USB core/HCD APIs, scatter-gather helpers, `usbip_common` transport helpers, stub list management.
- Integration role: RX thread parses PDUs, validates target device and endpoint, reconstructs URBs from wire format, receives payload/iso descriptors, optionally rewrites special control requests, and submits URBs to the physical device.
- Risks: SG fallback is complex: if the host HCD lacks SG support, one wire request becomes multiple URBs that later must be reassembled; malformed flags/endpoints/iso counts trigger event-driven teardown; some tweak paths directly execute operations instead of submitting the original URB.
- Study notes: special control requests are intercepted because raw forwarded control URBs are insufficient for `CLEAR_FEATURE(HALT)`, `SET_INTERFACE`, `SET_CONFIGURATION`, and port reset semantics.
