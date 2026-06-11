# Research: sources/bpf-next/samples/ftrace/ftrace-direct-multi-modify.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/ftrace/ftrace-direct-multi-modify.c`
- Purpose: multi-site version of the direct-call modification sample, instrumenting both `wake_up_process` and `schedule`.
- Key symbols: direct handlers accept `unsigned long ip` to identify which trace site fired; assembly trampolines recover/pass the traced instruction pointer to `my_direct_func1/2`; background thread flips between two trampolines with `modify_ftrace_direct()`.
- Dependencies/integration: same direct ftrace APIs as the previous file, but with two filter IPs applied to one `ftrace_ops`.
- Risks/study notes: per-arch IP recovery logic differs materially, especially on PPC and ARM64; because one trampoline services multiple call sites, tracing output depends on correct IP reconstruction.
