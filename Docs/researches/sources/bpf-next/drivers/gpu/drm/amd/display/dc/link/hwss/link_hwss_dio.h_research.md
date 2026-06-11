# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.h

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.h`
- Purpose: public declarations for the DIO HWSS implementation and its helper entry points.
- Important symbols: `get_dio_link_hwss`, `can_use_dio_link_hwss`, stream setup/reset APIs, DP test/lane/allocation helpers, and audio helpers.
- Dependencies: includes `link_hwss.h` and `link_service.h`, exposing types like `pipe_ctx`, `dc_link`, `link_resource`, and lane/allocation structs.
- Integration role: header consumed by other HWSS variants that reuse DIO behavior and override only selected callbacks.
- Risks: interface is broad and low-level; callers need consistent `pipe_ctx`/`link_res` population or the underlying implementation will dereference invalid resources.
- Study notes: this header effectively defines the common contract for non-HPO DP/TMDS-style link sequencing.
