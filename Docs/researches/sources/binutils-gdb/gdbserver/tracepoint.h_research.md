# Research: sources/binutils-gdb/gdbserver/tracepoint.h

Source group: `group-000411-e6835de04767`
Grouped report: `Docs/researches/groups/group-000411-e6835de04767_research.md`

## `sources/binutils-gdb/gdbserver/tracepoint.h`
Purpose: public interface and ABI-control macros for tracepoint support shared between `gdbserver` and the in-process agent build.

Important symbols/configuration:
- Export control macros:
  - `IP_AGENT_EXPORT_FUNC`
  - `IP_AGENT_EXPORT_VAR`
  - `IP_AGENT_EXPORT_VAR_DECL`
- `IPA_BUFSIZ` fixes the small diagnostic buffer size used for trampoline/setup errors.
- Declares global control points such as `tracing`, `disconnected_tracing`, `stop_tracing`, query/set handlers, traceframe readers, fast-trace collection inspection, and agent helper accessors (`get_raw_reg_func_addr`, TSV getter/setter function addresses).
- Defines `fast_tpoint_collect_status` and `enum class fast_tpoint_collect_result`.

Dependencies:
- Requires shared types like `thread_info`, `CORE_ADDR`, `ULONGEST`, `regcache`, `target_desc`, `eval_agent_expr_context`.
- `IN_PROCESS_AGENT` branch declares low-level IPA hooks such as `initialize_low_tracepoint`, register suppliers, trampoline/jump-pad allocation.

Integration role:
- Separates host-only and IPA-only APIs at compile time while preserving a common source base.
- Encodes which IPA symbols must remain exported and C-linkage stable for host lookup.

Risks:
- This header is part of the implicit host/IPA ABI; changing export macros, symbol names, or function signatures can break runtime symbol lookup.
- Duplicate `stop_tracing` declaration appears in both common and non-IPA sections; harmless but worth noting during refactors.

Study notes:
- Use this as the map for what `tracepoint.cc` intentionally exposes across the host/inferior boundary.
- The comments around exported variables explain why definitions often use separate `extern "C"` blocks.
