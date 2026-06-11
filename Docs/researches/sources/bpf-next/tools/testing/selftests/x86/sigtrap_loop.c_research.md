# Research: sources/bpf-next/tools/testing/selftests/x86/sigtrap_loop.c

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/sigtrap_loop.c`
Purpose: regression test for infinite `SIGTRAP` delivery on repeated single-step traps at the same instruction pointer. Important symbols: local `sethandler()`, `sigtrap()` with `loop_count_on_same_ip` and `last_trap_ip`, inline asm that sets TF via `push/popf` and executes four instructions. Dependencies/integration: standalone userspace test using `ucontext_t` register access; has x86_64 redzone avoidance via temporary `%rsp` adjustment. Risks/study notes: the heuristic is “same RIP more than 10 times == loop”; this detects non-progressing trap delivery rather than exact trap counts, so it is aimed at kernel trap-handling livelock bugs.
