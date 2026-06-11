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
