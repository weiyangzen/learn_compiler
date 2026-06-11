# Research: sources/elfutils/tests/backtrace-dwarf.c

Source group: `group-004721-93a6a0a63e21`
Grouped report: `Docs/researches/groups/group-004721-93a6a0a63e21_research.md`

## `sources/elfutils/tests/backtrace-dwarf.c`
- Purpose: tests unwinding through complicated DWARF expressions by attaching to a traced child running `cleanup-13.c`.
- Important symbols: `report_pid` and `pid_to_dwfl` establish a DWFL process view; `frame_callback` prints PCs/symbols and exits successfully once `main` is found; `main` forks, waits for child `SIGABRT`, then unwinds it.
- Dependencies: Linux-only `ptrace`/`waitpid` plus `dwfl_linux_proc_report` and `dwfl_linux_proc_attach`.
- Integration role: end-to-end unwinder regression for process attach and DWARF-expression handling, using a nontrivial child workload from included source.
- Risks: success criterion is “eventually find `main`”, so it is broad rather than exhaustive; depends on signal-stop behavior and symbol resolution.
- Study notes: inclusion of `cleanup-13.c` via macro-renamed `main` shows this test is piggybacking on another generated control-flow shape.
