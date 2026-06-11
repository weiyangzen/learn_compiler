# Research: sources/bpftool/src/pids.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/pids.c`
- Purpose: Builds and emits “which PIDs reference this BPF object?” tables for programs/maps/links/BTF objects.
- Important symbols/configuration: Public helpers `build_obj_refs_table()`, `delete_obj_refs_table()`, `emit_obj_refs_plain()`, `emit_obj_refs_json()`. Skeleton-backed path uses `add_ref()` and `pid_iter_bpf`.
- Dependencies/integration: Integrated into `map.c` and `prog.c` via shared `refs_table`; optionalized by `BPFTOOL_WITHOUT_SKELETONS`.
- Risks and study notes: Without skeleton support it degrades to `-ENOTSUP`; duplicate PID suppression is per object ID only; iterator loading intentionally suppresses libbpf noise unless verifier logs are enabled.
