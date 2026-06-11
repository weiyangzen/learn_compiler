# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.c

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_edid_parser.c`
- Purpose: thin forwarding layer from DC into DMCU EDID/VSDB parsing services.
- Important symbols/config: `dc_edid_parser_send_cea`, `dc_edid_parser_recv_cea_ack`, `dc_edid_parser_recv_amd_vsdb`; each fetches `dc->res_pool->dmcu`, checks `is_dmcu_initialized`, then conditionally invokes a function pointer.
- Dependencies/integration/risk: depends on `dce/dce_dmcu.h` and `dc_edid_parser.h`; integration point is firmware-assisted parsing rather than direct parser logic. Risk is intentionally minimal behavior: missing DMCU support silently returns `false`, so callers must distinguish “unsupported/unavailable” from actual parse failure.
