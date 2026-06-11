# Research: sources/bpf-next/drivers/gpu/drm/bridge/sil-sii8620.c

Source group: `group-001618-4fdd5158356c`
Grouped report: `Docs/researches/groups/group-001618-4fdd5158356c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/sil-sii8620.c`
- Purpose: DRM bridge driver for the newer Silicon Image SiI8620 MHL/HDMI bridge, with support for MHL1/MHL3/eCBUS-S negotiation, EDID fetching, MSC/eMSC messaging, burst transfers, and optional RCP remote-control input via RC core.
- Important symbols/config: `struct sii8620` holds bridge state, a sticky error code, current MHL mode/sink type, devcap/xdevcap/status arrays, EDID, extcon state, a message-transport queue (`mt_queue`), and eMSC burst TX/RX bookkeeping. `sii8620_i2c_page[]` maps the driver’s 16-bit register space onto multiple I2C slave pages.
- Core control flow: Low-level access goes through `sii8620_read_buf()/write_buf()/setbits()`. Higher-level control is built around queued MSC transactions (`struct sii8620_mt_msg`, `sii8620_mt_work()`), Gen2 write bursts, EDID fetching (`sii8620_fetch_edid()`), sink classification, mode selection (`sii8620_set_mode()`), and video start/stop. `sii8620_irq_thread()` demultiplexes the packed FAST interrupt bitmap and advances the protocol state machine.
- Dependencies: I2C, clocks, regulators, GPIO, extcon, RC core, DRM bridge helpers, HDMI/MHL infoframe helpers, and MHL protocol constants from `drm/bridge/mhl.h`.
- Integration role: It is a protocol-heavy bridge driver rather than a simple register shim. Extcon can control cable insertion/removal; without extcon it runs in an always-on style. Bridge hooks are limited to attach/detach/mode validation/fixup, while most runtime behavior is interrupt-driven.
- Risks: The driver is complex and highly stateful. Many failure paths collapse into `ctx->error`, and IRQ handling responds by disconnecting/resetting, which is robust but makes root-cause tracing harder. `sii8620_mode_fixup()` stores the raw return of `sii8620_is_packing_required()` into `use_packed_pixel`; unsupported modes return `-1`, which is truthy if reached despite `mode_valid()`. `sii8620_detach()` visibly calls both `rc_unregister_device()` and `rc_free_device()`, which is a lifecycle hazard.
- Study notes: Read it in four chunks: register I/O helpers, MSC/eMSC transport queue, EDID/sink discovery, and IRQ/state transitions. The packed-pixel path is central because it determines whether higher pixel clocks fit within MHL bandwidth.
