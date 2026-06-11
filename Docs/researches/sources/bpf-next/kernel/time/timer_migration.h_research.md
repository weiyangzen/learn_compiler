# Research: sources/bpf-next/kernel/time/timer_migration.h

Source group: `group-003941-87a14728a8f9`
Grouped report: `Docs/researches/groups/group-003941-87a14728a8f9_research.md`

## `sources/bpf-next/kernel/time/timer_migration.h`
- Purpose: Declares the timer-migration data structures and public APIs used by the timer core when `CONFIG_SMP` and `CONFIG_NO_HZ_COMMON` are enabled.
- Important symbols:
  - `TMIGR_CHILDREN_PER_GROUP` = 8, and must stay power-of-two.
  - `struct tmigr_event`: queue node, owning CPU, `ignore` hint.
  - `struct tmigr_group`: per-level hierarchy node with `lock`, `parent`, `groupevt`, `next_expiry`, `events`, atomic `migr_state`, topology/setup metadata.
  - `struct tmigr_cpu`: per-CPU state with `available`, `idle`, `remote`, group link, `wakeup`, and `cpuevt`.
  - `union tmigr_state`: compact atomic state packing `active`, `migrator`, `seq` into `u32`.
  - Exported APIs: `tmigr_handle_remote()`, `tmigr_requires_handle_remote()`, `tmigr_cpu_activate()`, `tmigr_cpu_deactivate()`, `tmigr_cpu_new_timer()`, `tmigr_quick_check()`.
- Dependencies/configuration:
  - Pulls in timerqueue types indirectly through users.
  - Provides stubbed inline no-op versions when SMP/nohz-common is absent; only a subset is stubbed here.
- Integration role:
  - Serves as the ABI between timer core code and the migration implementation in `timer_migration.c`.
  - Encodes which fields are stable for lockless reads (`groupmask`, sometimes `parent`) and which need spinlock/atomic sequencing.
- Risks:
  - The header comments explicitly warn that `parent` can change when a new top level is added; callers must not repeatedly dereference it locklessly within one logical action.
  - `union tmigr_state` is packed and endian-sensitive; comments instruct callers to update via split members, not by bit twiddling raw `state`.
  - Header comment for `tmigr_cpu` still mentions `@online`, but the struct field is `available`; that mismatch is documentation drift worth noting when studying.
- Study notes:
  - This header carries the invariants needed to understand the `.c` file; the comments around `parent`, `next_expiry`, and `seq` are especially important.
  - The no-op stub section shows intended call sites: timer code can compile the same calls regardless of config.
