# Research: sources/bpf-next/tools/perf/util/probe-finder.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/probe-finder.c`
- Purpose: converts perf probe specifications plus DWARF/libdw debug info into concrete `probe_trace_event` definitions, available variable lists, reverse mappings, and source line ranges.
- Important symbols: variable conversion pipeline `convert_variable_location/type/fields()` and `find_variable()`, point resolution `find_probe_point_by_line()/by_func()/lazy()`, core walker `debuginfo__find_probe_location()`, event emission `add_probe_trace_event()`, post-pass `fill_empty_trace_arg()`, reverse lookup `debuginfo__find_probe_point()`, range lookup `debuginfo__find_line_range()`, and source resolution `find_source_path()`.
- Dependencies/config: depends on libdw/libdwfl abstractions, DWARF helpers in `dwarf-aux.h`, perf probe syntax/types, `probe_file` feature queries like `immediate_value_is_supported()`/`probe_type_is_available()`, build-id based debuginfod/source lookup, and globals in `probe_conf`/`symbol_conf`.
- Integration role: central semantic layer between user-facing probe expressions (`func:line`, lazy source patterns, `$vars`, field dereferences, casts) and low-level tracefs command strings produced elsewhere.
- Risks: many paths assume partial DWARF quality and fall back heuristically; inline/function-instance handling is complex and can yield multiple candidates; lazy source matching opens source files directly and depends on path reconstruction; several behaviors are conditional on kernel probe type support, so generated argument encodings vary by runtime environment.
- Study notes: `skip_empty_arg` plus `fill_empty_trace_arg()` is a notable trick for multiprobe creation when immediate values are supported; string casts append extra dereference refs and set `user_access` on those refs for `ustring`/user memory paths.
