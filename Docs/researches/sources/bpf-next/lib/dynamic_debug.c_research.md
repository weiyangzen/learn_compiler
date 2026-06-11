# Research: sources/bpf-next/lib/dynamic_debug.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/dynamic_debug.c`
- Purpose: runtime control plane for `pr_debug()`/`dev_dbg()` callsites collected in linker sections (`__start___dyndbg`/`__stop___dyndbg`), with procfs/debugfs and boot/module parameter entrypoints.
- Important symbols/config: `struct ddebug_table`, `struct ddebug_query`, `ddebug_change()`, `ddebug_exec_queries()`, class handling via `ddebug_class_map` and `param_set_dyndbg_classes()`, emitters `__dynamic_pr_debug()` / `__dynamic_dev_dbg()` / netdev / ibdev variants; behavior changes under `CONFIG_JUMP_LABEL`, `CONFIG_MODULES`, `CONFIG_NET`, `CONFIG_INFINIBAND`.
- Dependencies/integration: uses global `ddebug_tables` under `ddebug_lock`, module notifiers to add/remove per-module tables, `debugfs`/`procfs` control files, `parse_args()` re-scan of boot cmdline, and static keys for enabling/disabling printing cheaply.
- Risks/study notes: parser is permissive and string-driven, so query semantics matter (`file:func`, anchored `format` with `^`, default exclusion of class-tagged sites unless queried); writes are serialized but matching is linear over all callsites; control input is capped at 4 KiB.
