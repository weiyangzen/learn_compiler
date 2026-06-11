# Research: sources/bpf-next/kernel/trace/trace_output.h

Source group: `group-003951-4572d2aff0f3`
Grouped report: `Docs/researches/groups/group-003951-4572d2aff0f3_research.md`

## `sources/bpf-next/kernel/trace/trace_output.h`
Purpose: public header for trace output helpers and trace event registry APIs used by other tracing code.

Important symbols/configuration: declarations for message-only printers, IP symbol printers, context/latency printers, `print_event_fields()`, event registry locks/finders, `trace_nop_print()`, and `trace_print_lat_fmt()`. Also defines `SEQ_PUT_FIELD` and `SEQ_PUT_HEX_FIELD`, plus the `print_function_args()` stub/real declaration split on `CONFIG_FUNCTION_TRACE_ARGS`.

Dependencies: `linux/trace_seq.h` and `trace.h`.

Integration role: shared interface layer consumed by tracers such as kprobe, kdb, and generic output code.

Risks: low; mostly ABI surface. Consumers must respect the config-dependent behavior of `print_function_args()`.

Study notes: the inline helpers `seq_print_ip_sym_offset()` and `_no_offset()` are convenience wrappers over flag manipulation.
