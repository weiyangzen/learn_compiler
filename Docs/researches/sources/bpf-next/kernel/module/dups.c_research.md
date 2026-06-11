# Research: sources/bpf-next/kernel/module/dups.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/dups.c`
- Purpose: debug/mitigation layer for duplicate `request_module()` autoload requests, reducing redundant userspace `modprobe` races.
- Important symbols: global list `dup_kmod_reqs`, `struct kmod_dup_req`, lookup `kmod_dup_request_lookup()`, public API `kmod_dup_request_exists_wait()` and `kmod_dup_request_announce()`, module parameter `module.enable_dups_trace`.
- Behavior: tracks first synchronous request per module name, lets later synchronous duplicates wait for its completion and share its return code, and lets nowait duplicates bail quickly; entries are completed asynchronously then deleted via delayed work.
- Dependencies/integration: called from `kmod.c` around `call_modprobe()`, protected by `kmod_dup_mutex` plus RCU list traversal.
- Risks/study notes: name matching is length+`memcmp`; duplicate suppression is heuristic and intentionally does not persist once userspace should already know the module is loaded. Comments document virtual-memory pressure as the design driver.
