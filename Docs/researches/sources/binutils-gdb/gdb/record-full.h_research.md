# Research: sources/binutils-gdb/gdb/record-full.h

Source group: `group-000346-1ca21ca3c47e`
Grouped report: `Docs/researches/groups/group-000346-1ca21ca3c47e_research.md`

## `sources/binutils-gdb/gdb/record-full.h`
- Purpose: public interface for the full record/replay target and its architecture-facing helpers.
- Important symbols:
  - `record_full_memory_query`: global policy flag for querying when an instruction’s memory effects cannot be recorded.
  - `enum record_result`: architecture hook return protocol shared with `gdbarch_process_record*`; distinguishes unsupported, failure, success, and “inferior stopped”.
  - `record_full_arch_list_add_reg`, `_add_mem`, `_add_end`: helper APIs used by per-architecture process-record implementations to describe an instruction’s effects.
  - `record_full_is_used`, `record_full_is_replaying`: target-state queries.
  - `record_full_gdb_operation_disable_set`: scoped suppression of log recording around internal writes.
- Dependencies:
  - Depends on `regcache`, `CORE_ADDR`, and `scoped_restore_tmpl`.
  - Its APIs are consumed by architecture-specific process-record hooks and by other record infrastructure.
- Integration role: this is the narrow contract between generic record-full machinery and architecture-specific instruction decoders.
- Risks:
  - Interface exposes mutable globals rather than per-target state.
  - `record_full_is_used` returns `int` rather than `bool`, reflecting older style.
- Study notes: pair this with the `record_full_message` call site in `record-full.c` to understand how arch hooks build one instruction’s delta list.
