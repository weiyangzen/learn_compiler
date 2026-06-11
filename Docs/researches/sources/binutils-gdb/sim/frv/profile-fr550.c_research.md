# Research: sources/binutils-gdb/sim/frv/profile-fr550.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr550.c`
- Purpose: FR550-specific profiling/timing model with a different hazard taxonomy from FR500/FR400, again gated by `WITH_PROFILE_MODEL_P`.
- Important symbols/config: `MODEL_FR550_DATA` tracks prior FR load, FR complex stage 1/stage 2, CCR complex, and MMAC accumulator usage. Helpers such as `set_use_is_fr_load`, `set_use_is_fr_complex_1`, `set_use_is_fr_complex_2`, and `set_use_is_acc_mmac` drive reuse-sensitive latency adjustments. `REG_OVERLAP` prevents false busy-count manipulation on overlapping register ranges.
- Core modeling pattern: pass 1 is usually pure wait logic; pass 2 combines floating-point/media resource waits (`post_wait_for_float`, `post_wait_for_media`) with register reuse heuristics from Table 14-15 comments, then updates per-register latency and per-resource occupancy.
- Dependencies/integration: shares the same simulator substrate as FR500 but uses FR550-specific state and resource helpers (`update_media_resource_latency`, `update_float_resource_latency`, `adjust_acc_busy_for_mmac`). Some generic units still reuse FR500 implementations (`u_check`, `u_spr2gr`, `u_clrgr`, `u_commit`, etc.).
- Integration role: models a later FRV core where floating-point/media pipelines and accumulator interactions are more explicitly separated than in FR500; it is the clearest example in this subset of architecture-specific hazard specialization.
- Risks: many helpers manipulate overlapping multi-register ranges, so off-by-one or width mistakes would corrupt hazard accounting; the file mixes “reset flag” semantics with “mark specific producer class” semantics, which is easy to misread during maintenance.
- Study notes: start with the helper layer (`REG_OVERLAP`, `adjust_*`, `restore_*`) before reading unit handlers. The FR550 model is easier to follow if treated as a dataflow engine over prior-use bitsets plus resource timelines.
