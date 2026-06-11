# Research: sources/bpf-next/tools/perf/arch/x86/tests/bp-modify.c

Source group: `group-004436-a5756e85652b`
Grouped report: `Docs/researches/groups/group-004436-a5756e85652b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/bp-modify.c`
**Purpose:** Tests ptrace-driven hardware breakpoint modification behavior on x86_64. **Key symbols/config:** `spawn_child()` creates a tracee that stops before calling `bp_1`; `bp_modify1()` sets DR0 to `bp_2`, rewrites it to `bp_1`, then confirms RIP stops at `bp_1`; `bp_modify2()` verifies that rewriting DR0 to `-1` fails and the original breakpoint still fires. **Dependencies/integration:** uses ptrace `PTRACE_POKEUSER/PEEKUSER/CONT/DETACH`, debug register layout, and the test harness. **Risks/study notes:** architecture-specific to x86 debug regs and assumes ptrace permissions plus stable user struct layout.
