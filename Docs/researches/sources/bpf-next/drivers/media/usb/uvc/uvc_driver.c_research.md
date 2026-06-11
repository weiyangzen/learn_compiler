# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_driver.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_driver.c`
- Purpose: main UVC USB driver: descriptor parsing, entity/stream discovery, device/chain registration, probe/disconnect/suspend/resume, privacy GPIO support, module parameters, and huge USB ID quirk table.
- Important symbols/configuration: `uvc_probe()`, `uvc_parse_control()`, `uvc_parse_streaming()`, `uvc_scan_device()`, `uvc_register_chains()`, and `uvc_ids[]`; module params include `clock`, `hwtimestamps`, `nodrop`, `quirks`, `trace`, `timeout`; privacy GPIO is modeled as an extra entity.
- Dependencies: USB core, V4L2/media-controller APIs, control/status/video/queue/meta submodules, GPIO consumer API, descriptor helpers, PM/autosuspend.
- Integration role: orchestrates the whole driver lifecycle. Probe parses VC/VS descriptors into entities and streams, constructs video chains, initializes controls, registers video/meta nodes, sets up status/IRQ handling, and applies device quirks.
- Risks: descriptor parsing is complex and defensive because many devices are malformed; chain scanning has both strict and fallback heuristics, so topology bugs can be hard to reason about; probe error unwinding crosses multiple subsystem registrations; the static USB ID table embeds many per-device behavior overrides.
- Study notes: best study path is descriptor parsing (`uvc_parse_*`) -> chain construction (`uvc_scan_*`) -> node registration (`uvc_register_*`) -> lifecycle (`uvc_probe`, suspend/resume). The file doubles as the quirk knowledge base for broken hardware.
