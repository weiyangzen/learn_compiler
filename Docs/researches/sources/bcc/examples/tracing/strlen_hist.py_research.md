# Research: sources/bcc/examples/tracing/strlen_hist.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/strlen_hist.py`
Purpose: system-wide histogram of `strlen` return values using a uretprobe and a log2 histogram. It is the simplest distribution example in this set.

Important symbols/configuration: eBPF uses `PT_REGS_RC(ctx)` to read the function return and `dist.increment(bpf_log2l(...))`. User space prints once per second with `dist.print_log2_hist(sym + " return:")` and clears the map.

Dependencies/integration/risk/study notes: attaches to libc `strlen` by symbol name, so correctness depends on the symbol being directly probeable. The companion `strlen_hist_ifunc.py` exists because this variant breaks on IFUNC-based `strlen` implementations.
