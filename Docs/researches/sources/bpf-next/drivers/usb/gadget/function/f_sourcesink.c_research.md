# Research: sources/bpf-next/drivers/usb/gadget/function/f_sourcesink.c

Source group: `group-003417-e2c63fcad193`
Grouped report: `Docs/researches/groups/group-003417-e2c63fcad193_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_sourcesink.c`
- Purpose: test/compliance gadget that continuously sources data IN and sinks data OUT, optionally validating payload patterns and exercising control-transfer paths.
- `struct f_sourcesink` stores bulk and optional isochronous endpoints, current altsetting, data pattern mode, isoc timing/packet/burst parameters, and queue depths/buffer sizes.
- Descriptors define one interface with alt `0` (bulk only) and alt `1` (bulk + isoc), with FS/HS/SS endpoint tables and SS companion descriptors. Strings expose “source and sink data”.
- `sourcesink_bind()` allocates one interface ID and endpoint set, clamps configuration (`bulk_maxburst`, `isoc_interval`, `isoc_mult`, `isoc_maxburst`), fills descriptor fields from instance options, and can degrade gracefully by removing the alt-1 descriptor slice if the controller lacks isoc endpoints.
- Runtime I/O is fully queued: `enable_source_sink()` configures/enables endpoints by speed and `source_sink_start_ep()` prequeues `bulk_qlen` / `iso_qlen` requests. `source_sink_complete()` validates OUT data (`check_read_data()`), regenerates IN patterns (`reinit_write_data()`), and resubmits requests indefinitely.
- `sourcesink_setup()` implements two vendor-specific ep0 tests (`0x5b` write-buffer fill, `0x5c` read-buffer echo) using the composite ep0 request buffer.
- Configfs exposes many tunables (`pattern`, `isoc_interval`, `isoc_maxpacket`, `isoc_mult`, `isoc_maxburst`, `bulk_buflen`, `bulk_maxburst`, `bulk_qlen`, `iso_qlen`), all guarded so they cannot change once instances are in use.
- Integration role: primarily a gadget-controller test vehicle; depends on `g_zero.h`, helper request alloc/free wrappers, and `lb_modinit()` / `lb_modexit()` for additional loopback support.
- Risks/study notes: descriptor arrays are global and are mutated/nullified when isoc endpoints are unavailable, which can affect later instances; pattern mismatches intentionally halt the OUT endpoint; the comment notes ep0 control-write data remains in the shared request buffer.
