# Research: sources/bpf-next/tools/perf/util/scripting-engines/trace-event-perl.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/scripting-engines/trace-event-perl.c`
- Purpose: embeds a Perl interpreter for `perf script`, maps tracepoint/perf events into Perl callbacks, exposes symbolic/flag metadata, and can generate a starter Perl script for all known events.
- Important symbols: interpreter bootstrap `xs_init()`, metadata definers `define_symbolic_*`/`define_flag_*`, recursive print-format walker `define_event_symbols()`, runtime dispatch `perl_process_tracepoint()`, `perl_process_event_generic()`, `perl_process_event()`, lifecycle `perl_start_script()/flush_script()/stop_script()`, generator `perl_generate_script()`, and exported `perl_scripting_ops`.
- Dependencies/config: Perl embedding API, libtraceevent `tep_*` parsing structures, perf callchain/thread/map/scripting context infrastructure.
- Integration role: one scripting backend under perf’s generic scripting framework, translating resolved tracepoint fields and callchains into Perl-space handlers such as `system::event`, `trace_begin`, `trace_end`, and `process_event`.
- Risks: global interpreter state (`my_perl`, `cur_field_name`, `zero_flag_atom`) is process-global and not thread-safe; handler discovery is stringly typed; generated script unpack formats are tied to struct layouts shown in comments and may drift if C layouts change.
- Study notes: tracepoint handlers receive common fields first, then event-specific fields; when no event-specific Perl callback exists, `trace_unhandled` is used if defined.
