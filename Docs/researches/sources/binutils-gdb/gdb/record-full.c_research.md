# Research: sources/binutils-gdb/gdb/record-full.c

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/record-full.c`
- Purpose: implements GDB’s `record-full` execution log target and the paired `record-core` replay target. It records per-instruction register/memory deltas during live execution, replays them forward/backward for reverse debugging, and can serialize/restore the log via an ELF core file section.
- Core data model:
  - `record_full_entry` is the log node type, tagged by `enum record_full_type` into `record_full_reg`, `record_full_mem`, or `record_full_end`.
  - `record_full_first` is the list anchor; `record_full_list` is dual-purpose: tail while recording, replay cursor while replaying.
  - `record_full_arch_list_head/tail` stage the current instruction’s deltas before appending to the main log.
  - `record_full_insn_num`, `record_full_insn_count`, `record_full_insn_max_num`, `record_full_stop_at_limit` control buffer accounting and eviction policy.
- Important symbols/configuration:
  - `RECORD_FULL_IS_REPLAY` treats “cursor not at tail” or global reverse execution as replay mode.
  - `DEFAULT_RECORD_FULL_INSN_MAX_NUM` defaults log size to 200000 instructions.
  - `record_full_memory_query` is exported and intended for arch hooks when memory recording is impossible.
  - `record_full_gdb_operation_disable` suppresses self-recording during internal GDB operations; `record_full_gdb_operation_disable_set()` provides scoped RAII use.
- Main record path:
  - `record_full_message` calls `gdbarch_process_record` / `gdbarch_process_record_signal` to let the architecture describe the current instruction’s touched registers/memory.
  - `record_full_arch_list_add_reg`, `_add_mem`, `_add_end` populate staged entries.
  - On success, the staged list is appended; when full, `record_full_list_release_first` evicts the oldest instruction.
- Main replay path:
  - `record_full_wait_1` switches between live-record stepping and replay emulation.
  - `record_full_exec_insn` swaps saved/live register contents and saved/live memory contents, allowing repeated forward/backward application of the same delta nodes.
  - Replay stop conditions include step completion, breakpoints, hardware watchpoints, recorded signals, beginning/end of history, and SIGINT.
- Target integration:
  - `record_full_base_target` centralizes record-target behavior common to live and core-backed replay: `wait`, `close`, `async`, reverse-exec support, bookmarks, save/restore, delete-log, goto APIs.
  - `record_full_target` wraps a live execution target and overrides resume/store/xfer/breakpoint plumbing.
  - `record_full_core_target` wraps a core file, exposing replay-only execution and writable cached section/register state without a live inferior.
- Breakpoint handling:
  - `record_full_breakpoints` tracks software breakpoints inserted while record targets are active.
  - During replay, breakpoints are tracked in GDB state only; they are not inserted into the underlying target.
  - During recording, the code still inserts breakpoints beneath for simplicity and for software single-step support.
- Save/restore format:
  - `save_record` writes an ELF core with extra `precord` section containing `RECORD_FULL_FILE_MAGIC`, then serialized log entries.
  - `record_full_restore` reads from a section named `"null0"` and reconstructs the linked list. That section-name mismatch is notable in the visible code.
  - Endianness normalization uses `netorder32`/`netorder64`.
- Dependencies:
  - Heavy coupling to `target_ops`, `regcache`, `gdbarch` process-record hooks, breakpoint/watchpoint queries, core/BFD helpers, event-loop async handlers, CLI command registration, and inferior/thread state.
- Risks:
  - Global/static state means this implementation is effectively singleton-oriented and may be fragile with multiple inferiors/targets.
  - Replay mutates inferior state by swapping saved/live bytes; correctness depends on strict cursor discipline and exception rollback paths.
  - Core save/restore section names appear inconsistent (`precord` on write vs `null0` on read), which would break reload unless corrected elsewhere.
  - Memory replay tolerates inaccessible memory by setting `mem_entry_not_accessible`; this preserves replay continuity but can silently degrade fidelity.
  - `record_full_insn_count = count + 1` in restore deserves scrutiny; it implies next inserted instruction number semantics rather than direct highest-count semantics.
- Study notes:
  - Read this with `record.c` for command flow and `record-full.h` for arch-hook contract.
  - The most important execution paths are `resume`, `record_full_wait_1`, `record_full_exec_insn`, `record_full_message`, `save_record`, and `record_full_restore`.
