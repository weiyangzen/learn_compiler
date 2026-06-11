# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_ext.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/trace_ext.c`
- Purpose: tests extension/freplace plus tracing layering: a base classifier program is replaced by an extension program, and that extension is then observed by fentry/fexit tracing.
- Important symbols: `test_trace_ext()`, `test_pkt_md_access`, `test_trace_ext`, `test_trace_ext_tracing`, and BSS counters `ext_called`, `fentry_called`, `fexit_called`.
- Dependencies: three skeletons, `pkt_v4`, `bpf_program__set_attach_target()`, and test-run support.
- Integration role: validates that freplace targets can themselves be traced and that call counts line up across base/extension/tracing layers.
- Risks: attach-target ordering matters; a wrong target FD or load order would invalidate the test.
- Study notes: follow the staged pipeline: load base program, open extension and set target, load tracing and set fentry/fexit targets to the extension.
