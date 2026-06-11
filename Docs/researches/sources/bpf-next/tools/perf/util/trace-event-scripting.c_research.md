# Research: sources/bpf-next/tools/perf/util/trace-event-scripting.c

Source group: `group-004563-d0a530b76582`
Grouped report: `Docs/researches/groups/group-004563-d0a530b76582_research.md`

## `sources/bpf-next/tools/perf/util/trace-event-scripting.c`
Implements scripting-engine registration and fallback behavior for Python/Perl trace-event scripts, plus sample-flag stringification. Important pieces are the `script_spec` registry, `script_spec__lookup/for_each`, `scripting_context__update`, unsupported-op stubs, and `perf_sample__sprintf_flags()`. Dependencies include optional libpython/libperl/libtraceevent build flags, `evsel__tp_format()`, and perf sample flag ABI. Integration role is plugin registration and scripting context propagation; risk is mostly build-time capability mismatch and the nontrivial flag-to-string encoding logic.
