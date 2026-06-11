# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.h`
- Purpose: public detection API for the link subsystem.
- Important symbols: `link_detect`, `link_detect_connection_type`, remote-sink add/remove, MST topology reset, status/HDCP queries, and DPRX state clearing.
- Dependencies: includes `link_service.h`.
- Integration role: this is the interface wired into `link_service` by `link_factory.c`.
- Risks: callers can manipulate remote sinks and topology state, so misuse can desynchronize software from actual hardware topology.
- Study notes: this header cleanly separates detection/state-query responsibilities from DPMS and validation.
