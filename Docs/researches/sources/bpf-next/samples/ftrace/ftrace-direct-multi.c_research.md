# Research: sources/bpf-next/samples/ftrace/ftrace-direct-multi.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-direct-multi.c`
- Purpose: sample for `register_ftrace_direct_multi()`-style usage by registering one direct trampoline for two functions.
- Key symbols: `my_direct_func(unsigned long ip)` prints the traced site; `ftrace_direct_multi_init()` filters on `wake_up_process` and `schedule`, then registers one direct trampoline.
- Dependencies/integration: uses direct ftrace plus architecture-specific trampoline assembly to pass the trace-site IP.
- Risks/study notes: minimal sample, but the same ABI sensitivity applies; unlike the modify variants, trampoline choice is fixed for module lifetime.
