# Research: sources/bpf-next/drivers/misc/mei/mei_lb.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/mei/mei_lb.c`
- Purpose: MEI client-bus driver for Intel “Late Binding” firmware upload/update, exposing `intel_lb_component_ops` to another Intel graphics-side component.
- Important symbols: v1 protocol constants `INTEL_LB_CMD/INTEL_LB_RSP`, v2 constants `MEI_LB2_CMD`, `MEI_LB2_FLAG_FST_CHUNK`, `MEI_LB2_FLAG_LST_CHUNK`; wire structs `mei_lb_req/rsp` and `mei_lb2_req/rsp`; entrypoints `mei_lb_push_payload_v1/v2()` and dispatcher `mei_lb_push_payload()`.
- Dependencies: MEI client bus send/recv APIs, DRM Intel component interfaces (`i915_component.h`, `intel_lb_mei_interface.h`), MKHI definitions from `mkhi.h`, PCI/device topology helpers.
- Integration role: binds as a MEI client driver on UUIDs `MEI_GUID_MKHI` and `MEI_GUID_LB`, then registers a component master so an Intel GPU-side requester can call `.push_payload`.
- Response handling: v1 validates MKHI group/command/result and supports short error replies; v2 validates transport header flags/status and chunks payloads to `mei_cldev_mtu(cldev)`.
- Risks: v2 uses repeated synchronous request/reply per chunk, so MTU assumptions and chunk flag correctness matter; response size may be shorter than full structs by design; the UUID check uses raw `memcmp()` on `uuid_le`; `payload + sent_data` relies on GNU `void *` arithmetic style.
- Study notes: compare component matching logic with `mei_pxp.c`; it distinguishes standalone PCI MEI devices from auxiliary-parent MEI devices by walking device parentage.
