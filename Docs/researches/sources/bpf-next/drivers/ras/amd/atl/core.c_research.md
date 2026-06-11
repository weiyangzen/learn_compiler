# Research: sources/bpf-next/drivers/ras/amd/atl/core.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/ras/amd/atl/core.c`
- Purpose: ATL entrypoint and top-level normalized-to-system-address translation pipeline.
- Important symbols: global `df_cfg`; translation helpers `addr_over_limit`, `legacy_hole_en`, `add_legacy_hole/remove_legacy_hole`, `get_base_addr`; exported pipeline `norm_to_sys_addr()`; CPU-family quirk detection `check_for_legacy_df_access()`; module init/exit registering `convert_umc_mca_addr_to_sys_addr` as a decoder.
- Dependencies: calls externally defined ATL stages `determine_node_id`, `get_address_map`, `denormalize_address`, and `dehash_address`; depends on x86 CPU feature matching, AMD NB presence, and RAS decoder registration.
- Integration role: orchestrates ATL as a reusable decoder service for other RAS code. It also initializes platform-wide DF configuration once at module load.
- Risks: returns `-EINVAL` cast to `unsigned long` on many failures, so callers must treat high unsigned values as errors; hole/base ordering differs for some DF revisions/modes via `late_hole_remove()`.
- Study notes: the translation sequence is explicit and worth memorizing: node selection -> map fetch -> denormalize -> optional base/hole add -> dehash -> final base/hole add -> limit check.
