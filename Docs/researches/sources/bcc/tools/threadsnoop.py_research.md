# Research: sources/bcc/tools/threadsnoop.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/threadsnoop.py`
Purpose: list new thread creation by tracing `pthread_create` entry and printing the start routine symbol. Important symbols: single `data_t` perf event with `ts`, `pid`, `start`, `comm`, BPF handler `do_entry`, and Python fallback from `pthread` to `libc` because newer glibc integrates pthreads. Dependencies/integration: BCC uprobe attachment, `b.sym()` for per-process symbolization, and a simple perf buffer loop; no kernel probes or filters. Risks/study notes: captures only library-level thread creation through `pthread_create`, not all kernel thread creation paths; symbol lookup may return `[unknown]`, in which case raw address is shown.
