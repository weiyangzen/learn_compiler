# Research: sources/binutils-gdb/gdb/breakpoint.h

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/breakpoint.h`
- Purpose: Core breakpoint/watchpoint API and data model for GDB. This header defines the high-level `breakpoint` abstraction, low-level `bp_location` instances, stop-status plumbing (`bpstat`), lifecycle enums, and the public breakpoint-management entry points used across the debugger.
- Important symbols/configuration:
  - Large breakpoint taxonomy in `enum bptype`, covering user breakpoints, watchpoints, internal stepping/call-dummy/exception/solib/thread/JIT/tracepoint kinds, and GNU ifunc resolver handling.
  - `bp_target_info` captures target-facing insertion data: placed/requested addresses, cached shadow bytes, kind, target-side conditions/commands, and persistence.
  - `bp_location` is refcounted and intrusive-list-backed; it stores per-location address, condition bytecode, insertion/enabled state, program space/address space ties, overlay/shlib state, and retirement bookkeeping for moribund locations.
  - `breakpoint` is the abstract base with virtual hooks for reset, insert/remove, hit detection, printing, condition handling, and resource accounting; subclasses include `code_breakpoint`, `watchpoint`, `tracepoint`, and `catchpoint`.
  - `bpstat` and `bpstat_what` model stop explanation and post-stop action selection.
  - Feature flags/globals include `debug_breakpoint`, `target_exact_watchpoints`, and formatting toggles like `fix_multi_location_breakpoint_output_globally`.
- Dependencies:
  - Pulls in frame/value/expression support, command scripts, probes, location specs, wait statuses, intrusive/refcount utilities, and target abstractions.
  - Uses many forward-declared GDB internals (`program_space`, `thread_info`, `inferior`, `symtab`, `symbol`, `minimal_symbol`, `gdbarch`).
- Integration role:
  - This is the central contract between breakpoint creation commands, stop processing, target insertion/removal, scripting bindings, and special runtime facilities like longjmp/exception handling and tracepoints.
  - The header exposes the functions that higher layers use to create, enable, disable, print, re-evaluate, and retire breakpoints.
- Risks:
  - State is distributed across both `breakpoint` and `bp_location`; correctness depends on preserving owner/location/bpstat relationships, especially after deletion or location recreation.
  - Thread/inferior/task/program-space scoping is subtle and partially inconsistent by comment.
  - Many internal breakpoint kinds encode debugger control flow; regressions here can break stepping, inferior calls, exception catching, or solib handling.
  - Multi-location and target-side-condition synchronization (`needs_update`, `condition_changed`) are easy places for stale state.
- Study notes:
  - Read top-down by abstraction: enums -> `bp_target_info` -> `bp_location` -> `breakpoint` subclasses -> `bpstat`.
  - The comments are unusually important: they explain lifetime edge cases, especially moribund locations, watchpoint scope breakpoints, and call-dummy/longjmp chains.
  - Public function prototypes near the end outline the operational surface area better than the class definitions alone.
