# Research: sources/bpf-next/tools/testing/selftests/livepatch/test-ftrace.sh

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/livepatch/test-ftrace.sh`
- Purpose: verifies livepatch interaction with `kernel.ftrace_enabled` and tracing of patched/traced functions.
- Key symbols: `set_ftrace_enabled`, `trace_function`, livepatch module `test_klp_livepatch`, traced function names `livepatch_cmdline_proc_show` and `cmdline_proc_show`.
- Dependencies: tracingfs/debugfs, sysctl, `/proc/cmdline`, ftrace-compatible kernel.
- Integration role: ensures livepatch registration conflicts with disabled ftrace are handled cleanly and that tracing and livepatch can coexist.
- Risks/study notes: uses `/proc/cmdline` content as functional proof of patching; depends on exact kernel rejection errno/message when ftrace handlers conflict.
