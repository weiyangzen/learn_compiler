# Research: sources/bcc/examples/tracing/strlen_snoop.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/strlen_snoop.py`
Purpose: traces `strlen()` arguments for a single target PID and prints the observed strings from libc calls. It is a PID-filtered, per-call variant of the `strlen` demos.

Important symbols/configuration: the BPF text is patched with a numeric `PID` constant; the eBPF program reads `PT_REGS_PARM1(ctx)` into an 80-byte buffer and emits it with `bpf_trace_printk`. User space filters out its own reader PID (`me = getpid()`).

Dependencies/integration/risk/study notes: relies on `bpf_trace_printk` and on the target calling libc `strlen` through the symbol BCC attaches to. The printed header says `STRLEN`, but the payload is actually the input string, so the example’s labeling is misleading.
