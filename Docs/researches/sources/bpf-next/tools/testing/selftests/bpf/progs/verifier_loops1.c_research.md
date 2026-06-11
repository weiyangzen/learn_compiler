# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_loops1.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_loops1.c`
Basic loop/recursion regression set covering bounded loops, CFG shapes with back-edges, intentionally infinite loops, recursive-call rejection, and a specific SCC bookkeeping bug. Important symbols are the small naked programs plus helper subprogs like `bounded_recursion__1()` and the `maybe_exit_scc_bug1` reproducer. Integration role is foundational verifier loop detection coverage; study notes are that some failures report “loop detected” while others surface as “program is too large,” reflecting different verifier paths.
