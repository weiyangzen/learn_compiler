# Research: sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.c

Source group: `group-002307-5e9e799bdfa9`
Grouped report: `Docs/researches/groups/group-002307-5e9e799bdfa9_research.md`

## `sources/bpf-next/drivers/misc/mei/hdcp/mei_hdcp.c`
Purpose: MEI client driver translating Intel display HDCP 2.2 operations into synchronous ME firmware command exchanges, then binding those ops into the i915 component framework.

Important symbols/configuration:
- Command wrappers like `mei_hdcp_initiate_session()`, `mei_hdcp_verify_receiver_cert_prepare_km()`, `mei_hdcp_get_session_key()`, `mei_hdcp_enable_authentication()`, `mei_hdcp_close_session()`.
- `mei_hdcp_ops` exports the translation layer as `struct i915_hdcp_ops`.
- Component glue: `mei_component_master_bind()`, `mei_hdcp_component_match()`, `mei_hdcp_probe()`.
- MEI client identity is fixed by `MEI_UUID_HDCP` and `mei_hdcp_tbl`.

Dependencies:
- Uses MEI client-bus APIs: `mei_cldev_enable/send/recv/disable`.
- Consumes DRM/i915 HDCP interfaces and component framework.
- Request/response structs and constants come from included HDCP headers, not shown here.

Integration role:
- Bridges display driver HDCP state machine to ME firmware services.
- Registers as a `mei_cl_driver`, then exposes itself as a component master so i915 can bind to it.

Risks:
- All firmware exchanges are synchronous `send` then `recv`; long or stalled firmware paths directly block caller context.
- Most failures collapse to `-EIO` after checking `header.status`, so caller loses detailed firmware reason codes.
- `verify_mprime` allocates a variable-size command using `data->k`; correctness depends on caller-populated topology sizes.

Study notes:
- The repeated request pattern is consistent: fill header/port, `mei_cldev_send()`, `mei_cldev_recv()`, validate `header.status`, copy HDCP payload back.
- Component matching is topology-based: it matches Intel VGA-class PCI display devices sharing the same PCH ancestry as the MEI device.
