# Research: sources/binutils-gdb/gprofng/src/gp-gmon.cc

Source group: `group-000474-394e88fc69f8`
Grouped report: `Docs/researches/groups/group-000474-394e88fc69f8_research.md`

## `sources/binutils-gdb/gprofng/src/gp-gmon.cc`
Provides the `gprofng display gmon` converter from `gmon.out` plus executable symbols into a gprofng experiment. `er_gmon` parses `-o/-O`, creates an experiment directory via `Coll_Ctrl`, then runs the pipeline `core_init` -> `gmon_out_read` -> `hist_assign_samples` -> `cg_traverse_arcs` -> `gen_gmon_map`/`gen_gmon_log`; the rest of the file serializes synthetic stack/profile packets (`ClockPacket`, `Frame_packet`, UID compression) into gprofng data files. Dependencies span the whole gmon import path and gprofng packet definitions; study risks are significant: DFS cycle handling in `dfn()` pushes on detecting a busy node but never visibly pops that extra frame, and traversal only starts from symbols without parents, so pure cycles/rootless SCCs may be skipped.
