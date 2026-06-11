# Research: sources/binutils-gdb/gdb/btrace.c

Source group: `group-000286-d3fa1d908dcc`
Grouped report: `Docs/researches/groups/group-000286-d3fa1d908dcc_research.md`

## `sources/binutils-gdb/gdb/btrace.c`
- Purpose: Implements per-thread branch tracing: enabling/disabling recording, fetching raw trace from targets, decoding it into function/instruction history, bridging decode gaps, iterating through history, and exposing maintenance commands.
- Important symbols/configuration:
  - Debugging macros `DEBUG` / `DEBUG_FTRACE`.
  - Large ftrace pipeline:
    - Segment naming/helpers: `ftrace_print_function_name`, `ftrace_print_filename`, `ftrace_print_insn_addr`.
    - Function-segment construction and linking: `ftrace_new_function`, `ftrace_new_call`, `ftrace_new_tailcall`, `ftrace_new_return`, `ftrace_new_switch`, `ftrace_new_gap`.
    - Call-stack repair: `ftrace_update_caller`, `ftrace_fixup_caller`, `ftrace_connect_backtrace`, `ftrace_bridge_gap`, `btrace_bridge_gaps`.
    - Instruction classification/update: `ftrace_classify_insn`, `ftrace_update_function`, `ftrace_update_insns`.
  - BTS decode path: `btrace_compute_ftrace_bts`.
  - Intel PT decode path (conditional on `HAVE_LIBIPT`): packet/insn decoding, event-to-aux-insn translation, memory callback, CPU errata config, gap handling, finalization.
  - Runtime control: `btrace_enable`, `btrace_disable`, `btrace_teardown`, `btrace_fetch`, `btrace_clear`, `btrace_free_objfile`.
  - Iterators and history management: `btrace_insn_*`, `btrace_call_*`, `btrace_set_*_history`, replay/empty queries.
  - Maintenance packet history commands and `maintenance btrace` initialization.
- Dependencies:
  - Uses target branch-trace APIs, register/frame/current-thread handling, symbol lookup, disassembly helpers, record subsystem, and optionally `libipt`.
  - PT decode depends on reading inferior code bytes through `target_read_code`.
- Integration role:
  - This is the implementation backbone for GDB’s branch-trace recording mode and execution-history/replay features.
  - It converts target-provided raw traces (`BTS` or `PT`) into a normalized `btrace_thread_info` model defined in `btrace.h`.
  - Also exposes maintenance/debug views of raw packets/blocks.
- Risks:
  - The call/return/tailcall reconstruction heuristics are intricate and architecture-sensitive; subtle symbol or decoder differences can corrupt logical history.
  - Gap bridging is heuristic, not proof-based; it can reconnect traces incorrectly when symbol identity is ambiguous.
  - PT support is highly conditional on libipt version/features; auxiliary event handling changes with compile-time capability.
  - Delta-stitching for BTS mutates both old and new trace state and assumes specific target semantics around partial blocks/current PC.
- Study notes:
  - Best reading order: fetch/enable/clear APIs first, then BTS/PT decode entry points, then the ftrace segment/linking helpers.
  - The “current PC” is appended as a synthetic final instruction/function segment and must be excluded by many iterators; several helpers encode this convention.
  - Maintenance commands operate on raw trace representations, not decoded function history.
