# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_cp_psp.h

Source group: `group-001397-4dcb9f1f6a76`
Grouped report: `Docs/researches/groups/group-001397-4dcb9f1f6a76_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dm_cp_psp.h`
- Purpose/integration: interface contract between Display Core and PSP/CPLIB for per-stream protection features such as ASSR and stream configuration updates.
- Key symbols/deps: `cp_psp_stream_config` packages OTG/DIG/link/stream/DIO/PHY indices plus flags like `assr_enabled`, `mst_enabled`, `dp2_enabled`, `usb4_enabled`, and `dpms_off`; `cp_psp_funcs` supplies `enable_assr` and `update_stream_config`.
- Risks/study notes: this is a narrow ABI-like header; field semantics are positional and hardware-facing, so any layout/meaning drift must be coordinated with the PSP side.
