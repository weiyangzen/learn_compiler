# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_module_attach.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_module_attach.c`
Attachment matrix for `bpf_testmod` events and functions across raw tracepoint, writable raw tracepoint, `tp_btf`, `fentry`, `fexit`, `fmod_ret`, and `kprobe.multi`. Important symbols are the various `handle_*` programs, `sz`/`retval` globals, and the writable bare tracepoint state variables. It integrates as module attach syntax and BTF signature coverage, including explicit module-qualified fentry syntax.
