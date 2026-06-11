# Research: sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_stats.h

Source group: `group-001451-d5a37d44cf3b`
Grouped report: `Docs/researches/groups/group-001451-d5a37d44cf3b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/inc/mod_stats.h`
- Purpose: public interface for a display statistics module.
- Important symbols: opaque-ish `mod_stats`, init structs `mod_stats_caps` and `mod_stats_init_params`, and update hooks like `mod_stats_update_event`, `mod_stats_update_flip`, `mod_stats_update_vupdate`, `mod_stats_update_freesync`.
- Dependencies: includes `dm_services.h`.
- Integration role: exposes a simple stats/event recording API to other display components.
- Risks/study notes: only declarations are visible; implementation details, storage costs, and threading assumptions are outside this subset.
