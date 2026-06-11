# Research: sources/bpf-next/net/9p/trans_usbg.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/9p/trans_usbg.c`
Purpose: combined USB gadget function driver plus 9P transport, allowing a USB peripheral to mount a host-exported filesystem over a simple bulk IN/OUT gadget protocol.

Important symbols/configuration:
- `struct f_usb9pfs` is both USB function runtime and 9P transport state: endpoints, `usb_request`s, `p9_client`, completions, buffer length.
- `struct f_usb9pfs_opts` / `struct f_usb9pfs_dev` manage configfs-instantiated gadget instances and tag-based lookup.
- Transport methods: `p9_usbg_create`, `p9_usbg_close`, `p9_usbg_request`, `p9_usbg_cancel`.
- USB request flow: `usb9pfs_transmit` queues IN transfer; `usb9pfs_tx_complete` marks request sent; `usb9pfs_queue_rx` queues OUT request; `usb9pfs_rx_complete` parses header and delivers reply.
- Configfs attribute `buflen` controls transfer buffer sizing; default is `16384`.
- `DECLARE_USB_FUNCTION(usb9pfs, ...)` exports gadget-function instantiation.

Dependencies/integration:
- Depends on composite gadget infrastructure and configfs-backed USB function instances.
- Integrates with 9P by registering `p9_usbg_trans`; mount source string is matched against per-instance `tag`.
- Shares request tag resolution logic with other 9P transports via `p9_parse_header`, `p9_tag_lookup`, `p9_client_cb`.

Risks:
- Transport is essentially single-flight: `p9_usbg_request` serializes on `received` then `send`, so throughput/concurrency is intentionally narrow.
- `p9_usbg_request` never sets `REQ_STATUS_UNSENT`, but `p9_usbg_cancel` only handles that state; cancel path looks ineffective for in-flight requests.
- `usb9pfs_clear_tx` only inspects `in_req->context`; receive-side cleanup/error propagation appears thinner.
- `p9_usbg_create` matches device tags with `strncmp(devname, dev->tag, strlen(devname))`, so prefix matches can succeed unexpectedly.
- `client->trans_mod->maxsize = usb9pfs->buflen` mutates the transport module field at runtime, which is unusual shared state.

Study notes:
- This file is half transport, half gadget-function implementation; study the configfs instance lifecycle separately from the request path.
- Descriptor blocks show the ABI surface to the USB host: vendor-specific interface with exactly two bulk endpoints.
