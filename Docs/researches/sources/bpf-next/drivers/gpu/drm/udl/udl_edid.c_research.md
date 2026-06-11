# Research: sources/bpf-next/drivers/gpu/drm/udl/udl_edid.c

Source group: `group-001817-149085429c3c`
Grouped report: `Docs/researches/groups/group-001817-149085429c3c_research.md`

## `sources/bpf-next/drivers/gpu/drm/udl/udl_edid.c`
- Purpose: EDID transport over vendor USB control messages and connection probing.
- Key symbols: `udl_read_edid_block`, `udl_probe_edid`, `udl_edid_read`.
- Dependencies/integration: uses `drm_edid_read_custom`, `drm_dev_enter/exit`, and raw USB control transfers.
- Risks: reads EDID byte-by-byte, so slow and failure-prone; “all zeros means disconnected” is a device-specific heuristic.
