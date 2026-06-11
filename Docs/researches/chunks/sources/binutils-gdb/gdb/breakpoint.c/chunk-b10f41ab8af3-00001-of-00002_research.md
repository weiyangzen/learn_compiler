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
