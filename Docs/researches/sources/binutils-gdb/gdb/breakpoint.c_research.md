# Research: sources/binutils-gdb/gdb/breakpoint.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/gdb/breakpoint.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/gdb/breakpoint.c/chunk-b10f41ab8af3-00001-of-00002_research.md` |
| 2 | 262144-459977 | `Docs/researches/chunks/sources/binutils-gdb/gdb/breakpoint.c/chunk-b10f41ab8af3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b10f41ab8af3-00001-of-00002`

## `sources/binutils-gdb/gdb/breakpoint.c` (partial chunk)

**Purpose**
This chunk is the core of GDB’s breakpoint subsystem. It owns breakpoint/watchpoint/tracepoint state, translates user- or internal breakpoint definitions into concrete `bp_location`s, synchronizes those locations with target execution state, evaluates stop conditions, and formats CLI/MI output. The visible code covers lifecycle management, insertion/removal policy, stop classification, watchpoint evaluation, and multiple internal event breakpoint families.

**Important symbols and configuration**
- Global containers:
  - `breakpoint_chain`: intrusive list of all breakpoint objects.
  - `bp_locations`: sorted global vector of concrete locations, used for fast address lookup and shadow-memory repair.
  - `moribund_locations`: removed locations retained temporarily for targets that may still report stale hits.
- Insertion policy:
  - `ugll_insert_mode` with `UGLL_DONT_INSERT`, `UGLL_MAY_INSERT`, `UGLL_INSERT`.
  - `breakpoints_should_be_inserted_now()` decides whether target state warrants insertion.
  - `always_inserted_mode`, `automatic_hardware_breakpoints`, `can_use_hw_watchpoints`.
- Condition evaluation:
  - `condition_evaluation_mode[_1]` and `translate_condition_evaluation_mode`.
  - `build_target_condition_list` offloads breakpoint conditions to target bytecode when possible.
- Dprintf configuration:
  - `dprintf_style` (`gdb`, `call`, `agent`), `dprintf_function`, `dprintf_channel`, `disconnected_dprintf`.
- Output/behavior toggles:
  - `debug_breakpoint`, `target_exact_watchpoints`,
    `fix_breakpoint_script_output_globally`,
    `fix_multi_location_breakpoint_output_globally`.

**Type and class structure**
- Breakpoint families visible here:
  - `ordinary_breakpoint`, `internal_breakpoint`, `momentary_breakpoint`,
    `dprintf_breakpoint`, `ranged_breakpoint`, `static_marker_tracepoint`,
    `longjmp_breakpoint`.
- Factory/dispatch helpers:
  - `new_breakpoint_from_type`, `bp_location_from_bp_type`,
    `momentary_breakpoint_from_master`.
- `bp_location` is the concrete target-facing unit; `breakpoint` is the logical object that can own multiple locations.
- `code_breakpoint::add_location` adjusts addresses via architecture hooks before registering a new location.

**Dependencies**
- Architecture/ABI and target control: `gdbarch`, `target`, `inferior`, `gdbthread`, `infrun`, `dummy-frame`, `jit`, `solib`, `probe`.
- Symbol/location parsing: `symtab`, `linespec`, `block`, `objfiles`, `expression`, `break-cond-parse`.
- UI/command integration: `cli/*`, `ui-out`, `mi-common`, `interps`, `extension`.
- The file depends heavily on virtual methods and enums declared in `breakpoint.h` and related headers; those definitions are not shown in this chunk.

**Integration role**
- Frontend entrypoints:
  - `condition_command`, `commands_command`, `info_breakpoints_command`, `info_watchpoints_command`.
- Target sync:
  - `insert_breakpoints`, `insert_breakpoint_locations`, `remove_breakpoints`, `remove_breakpoints_inf`, `detach_breakpoints`.
- Stop processing:
  - `build_bpstat_chain` builds stop explanations.
  - `bpstat_stop_status` applies condition/thread/frame/ignore-count logic.
  - `bpstat_what` maps resulting bpstats to infrun actions.
  - `bpstat_do_actions` executes breakpoint command lists.
- Lifecycle hooks:
  - `update_breakpoints_after_exec`, `breakpoint_init_inferior`,
    `breakpoint_program_space_exit`,
    shared-library/JIT/overlay/longjmp/exception master breakpoint creation and cleanup.

**High-risk / subtle areas**
- Global mutable state is extensive; ordering bugs around `bp_locations`, `inserted`, `needs_update`, and `moribund_locations` are plausible.
- Program-space vs address-space distinctions are critical. Many functions intentionally switch current program space/thread before parsing or target operations.
- Condition offload is mixed-mode: duplicate locations at same address may force host-side fallback if any condition cannot be compiled to agent bytecode.
- Watchpoints are especially fragile:
  - local-scope watchpoints depend on frame validity and thread context,
  - hardware/software downgrade/upgrade is dynamic,
  - read/access watchpoints need target capability fallbacks,
  - out-of-scope watchpoints self-delete.
- Shared-library unload and overlay handling avoid corrupting memory by refusing to restore stale shadow bytes in some cases.
- Breakpoint command execution is reentrancy-sensitive; `bpstat_do_actions_1` guards against recursion and handles commands that resume execution.
- This chunk ends mid-`code_breakpoint` constructor, so breakpoint-construction details continue outside the visible text.

**Study notes**
- Best reading path for control flow:
  1. `build_bpstat_chain`
  2. `bpstat_stop_status`
  3. `bpstat_what`
  4. `bpstat_do_actions`
- Best reading path for target sync:
  1. `update_watchpoint`
  2. `should_be_inserted`
  3. `insert_bp_location`
  4. `remove_breakpoint_1`
- Key conceptual split:
  - logical breakpoint object vs concrete `bp_location`;
  - host-side vs target-side condition/command evaluation;
  - user-visible breakpoints vs internal event breakpoints.
- Follow up in the next chunk for:
  - completion of `code_breakpoint::code_breakpoint`,
  - `update_global_location_list` implementation,
  - breakpoint creation/reset flows that are only declared or partially visible here.

### Chunk 2: `chunk-b10f41ab8af3-00002-of-00002`

## `sources/binutils-gdb/gdb/breakpoint.c`

Partial chunk view of the breakpoint subsystem’s middle/later implementation. This region is the operational core for turning parsed locations into installed breakpoint/watchpoint/tracepoint objects, keeping location state synchronized with targets, and exposing the user CLI.

**Purpose**
- Implements breakpoint creation from parsed location specs and `symtab_and_line` results, including pending breakpoints, per-location conditions, dprintfs, ranged breakpoints, watchpoints, fast/static tracepoints, and momentary/internal breakpoints.
- Owns the global bp-location synchronization path: sort locations, detect duplicates, preserve inserted state, update target-side conditions, download tracepoints, and retire removed locations safely.
- Registers most breakpoint-related CLI commands and settings in `INIT_GDB_FILE (breakpoint)`.

**Important symbols and configuration**
- Creation pipeline:
  - `create_breakpoint`, `create_breakpoint_sal`, `create_breakpoints_sal`
  - `parse_breakpoint_sals`, `breakpoint_sals_to_pc`, `resolve_sal_pc`
  - `breakpoint_ops_for_location_spec`, `find_program_space_for_breakpoint`
- Location/state maintenance:
  - `update_global_location_list`, `force_breakpoint_reinsertion`, `swap_insertion`
  - `bp_location_ptr_is_less_than`, `bp_locations_target_extensions_update`
  - `update_breakpoint_locations`, `breakpoint_re_set`, `breakpoint_re_set_one`
- Breakpoint class methods visible here:
  - Base `breakpoint` virtuals default to hard assert if not overridden.
  - `code_breakpoint` handles normal/hardware insertion/removal and re-setting.
  - `ordinary_breakpoint`, `dprintf_breakpoint`, `tracepoint`, `internal_breakpoint`, `momentary_breakpoint`, `ranged_breakpoint`, `watchpoint`, `masked_watchpoint`.
- CLI entry points:
  - `break`, `tbreak`, `hbreak`, `thbreak`, `dprintf`, `break-range`
  - `watch`, `rwatch`, `awatch`
  - `trace`, `ftrace`, `strace`
  - `enable`, `disable`, `delete`, `clear`, `ignore`, `save breakpoints`, `save tracepoints`
- User-visible settings wired here:
  - `pending_break_support`
  - `automatic_hardware_breakpoints`
  - `always_inserted_mode`
  - `can_use_hw_watchpoints`
  - `condition_evaluation_mode_1`
  - dprintf style/function/channel/disconnected mode

**Dependencies**
- Heavy reliance on GDB core abstractions: `gdbarch`, `symtab_and_line`, `program_space`, `thread_info`, `inferior`, `bp_location`, `bpstat`, `ui_out`, `location_spec`, `expression`.
- Parsing/symbol resolution depends on `decode_line_full`, `parse_exp_1`, `block_for_pc`, `find_sal_for_pc`, `find_pc_for_line`, `find_pc_range_for_sal`.
- Target integration is extensive:
  - software/hardware breakpoints: `target_insert_breakpoint`, `target_insert_hw_breakpoint`
  - watchpoints: `target_insert_watchpoint`, masked-watchpoint APIs
  - tracepoints: `target_can_download_tracepoint`, `target_download_tracepoint`
  - condition offload and resource checks
- Uses observer hooks for solib unload, objfile free, memory writes, thread/inferior lifecycle, and proceed events.

**Integration role**
- This is the bridge between CLI/user intent and target-facing breakpoint machinery.
- It also mediates symbol churn: re-resolving breakpoints after shared-library/object-file changes, preserving enable state where possible, and remapping static tracepoints heuristically.
- `until`/`advance` support is implemented as a thread FSM backed by temporary breakpoints.

**Risks / fragile areas**
- `update_global_location_list` is highly stateful: insertion state, duplication, target-side condition updates, moribund-location heuristics, and ordering all interact. Small changes here can cause duplicate insertion, stale conditions, or missed removals.
- Pending-breakpoint and parse-extra handling in `create_breakpoint` has many special cases (`bp_dprintf`, forced conditions, thread/inferior/task parsing).
- Watchpoint parsing in `watch_command_1` scans suffix tokens backwards; mixed syntax (`thread`, `task`, `mask`, `if`) is easy to regress.
- Static tracepoint remapping is heuristic. `update_static_tracepoint` can misassociate markers when string IDs are reused.
- Non-stop moribund-location retirement is explicitly heuristic and can mis-handle late SIGTRAPs on targets that adjust PC after breakpoints.
- Re-set logic depends on temporarily forcing manual language mode and restoring current pspace/thread correctly; context leakage would cause wrong reparsing.

**Study notes**
- Read this chunk in four passes:
  1. Creation path: `create_breakpoint` through `install_breakpoint`.
  2. Target sync path: `update_global_location_list`.
  3. Type-specific behavior: watchpoint/tracepoint/dprintf/ranged breakpoint virtuals.
  4. CLI/bootstrap: `INIT_GDB_FILE (breakpoint)`.
- The most important invariant is that per-breakpoint `m_locations` and global `bp_locations` are separate views that must stay consistent while targets may already have instructions/watchpoints inserted.
- The visible code strongly suggests breakpoint behavior is defined more by lifecycle/state transitions than by parsing alone; understanding `inserted`, `duplicate`, `enabled`, `disabled_by_cond`, `shlib_disabled`, and `condition_changed` is essential.
