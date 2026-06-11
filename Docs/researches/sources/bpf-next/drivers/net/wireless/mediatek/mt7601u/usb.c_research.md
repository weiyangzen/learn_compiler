# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.c

Source group: `group-002846-8d51ebe67ca2`
Grouped report: `Docs/researches/groups/group-002846-8d51ebe67ca2_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt7601u/usb.c`
- Purpose: USB probe/disconnect/PM entrypoints plus buffer allocation, URB submission, vendor control transfer helpers, and register read/write plumbing.
- Important symbols: `mt7601u_usb_submit_buf()`, `mt7601u_vendor_request()`, `mt7601u_rr/wr/rmw/rmc()`, `mt7601u_assign_pipes()`, `mt7601u_probe()`.
- Integration role: this is the hardware transport backbone for the whole driver. Register accesses go through vendor requests; bulk endpoints carry RX/TX/MCU traffic; probe initializes `mt7601u_dev`, validates chip revision, then calls hardware init/registration.
- Dependencies: uses endpoint enums/constants from `usb.h`, tracepoints from `trace.h`, and higher-level init helpers from unseen files.
- Risks: endpoint assignment assumes exact counts (`__MT_EP_IN_MAX`, `__MT_EP_OUT_MAX`); vendor requests retry transient errors but mark device removed on `-ENODEV`; open-coded 16-bit split writes mean register ABI is little-endian and offset-limited.
