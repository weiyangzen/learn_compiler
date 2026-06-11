# Research: sources/bpf-next/drivers/usb/storage/protocol.h

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/protocol.h`
- Purpose: public header for protocol entry points and transfer-buffer helpers.
- Important symbols/config: declares protocol handlers and `enum xfer_buf_dir { TO_XFER_BUF, FROM_XFER_BUF }`; exposes `usb_stor_access_xfer_buf()` and `usb_stor_set_xfer_buf()`.
- Dependencies/integration: shared by quirk transports that need to synthesize inquiry/sense/capacity data or bounce data through SG lists.
- Risks/study notes: this is a narrow API surface, but many device-specific drivers depend on it for data marshaling correctness.
