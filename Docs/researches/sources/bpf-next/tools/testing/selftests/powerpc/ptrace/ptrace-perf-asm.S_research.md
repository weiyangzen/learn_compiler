# Research: sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-asm.S

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-asm.S`
Purpose: tiny assembly fixtures used to test interaction between perf watchpoints and ptrace watchpoints. Important symbols/config: `same_watch_addr_child` with labeled `same_watch_addr_load/trap`, and `perf_then_ptrace_child` with back-to-back `ld` instructions labeled `load1/load2/trap`. Integration role: gives the C test precise PCs to compare against when distinguishing before-execute ptrace semantics from after-execute perf semantics. Risks/study notes: correctness depends on each instruction staying exactly where the C test expects.
