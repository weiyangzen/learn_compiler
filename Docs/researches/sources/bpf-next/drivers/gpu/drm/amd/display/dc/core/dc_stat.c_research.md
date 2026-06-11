# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_stat.c

Source group: `group-001386-634ae94bfc2a`
Grouped report: `Docs/researches/groups/group-001386-634ae94bfc2a_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_stat.c`

- Purpose: lock-light status retrieval wrapper for DMUB notifications and GPINT dataout.
- Important symbols/configuration: `dc_stat_get_dmub_notification`, `dc_stat_get_dmub_dataout`.
- Dependencies: `dc->ctx->dmub_srv->dmub`, `dmub_srv_stat_get_notification`, `dmub_srv_get_gpint_dataout`, and `get_link_index_from_dpia_port_index`.
- Integration role: exposes a safe polling path for firmware-originated events without taking the normal DAL/DC locks. It also normalizes DPia-originated notification instances into DC `link_index`.
- Risks: comments explicitly state these entry points must not touch ordinary mutable DC state. They rely on DMUB service calls succeeding and only guard with `ASSERT(status == DMUB_STATUS_OK)`, so production failure behavior depends on assertion policy.
- Study notes: the notable semantic behavior is the post-processing of `notify->instance` into `notify->link_index` for HPD/AUX/DPIA-related notifications; consumers should use the normalized field.
