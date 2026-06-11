# Research: sources/bpf-next/drivers/nfc/pn533/usb.c

Source group: `group-002925-5373b9bfea56`
Grouped report: `Docs/researches/groups/group-002925-5373b9bfea56_research.md`

## `sources/bpf-next/drivers/nfc/pn533/usb.c`
- Purpose: USB transport for PN533-family devices, including special ACR122 handling.
- Important symbols: `struct pn533_usb_phy`, in/out/ack URBs, `pn533_usb_send_frame()`, ACK/response handlers, `pn533_usb_abort_cmd()`, and ACR122-specific frame ops/CCID helpers.
- Dependencies: USB bulk URBs, PN533 core helpers, and optional alternative frame ops for ACR122.
- Integration role: sends one request at a time, then arms the IN URB for either ACK+response or direct response depending on transport protocol type. Probe selects device type/protocols from USB IDs, optionally powers on ACR122 readers, runs common setup, and registers NFC.
- Risks: ownership and teardown of URBs/buffers are manual and spread across several error paths. ACR122 deviates from the normal PN533 framing model, so `frame_ops` correctness is critical. Abort on ACR122 intentionally does nothing because the device reacts badly to standard cancel flow.
- Study notes: `pn533_out_complete()` converts bulk-write completion into a synchronous wait primitive, so TX is serialized at the USB-transport layer before the shared PN533 command queue even considers responses.
