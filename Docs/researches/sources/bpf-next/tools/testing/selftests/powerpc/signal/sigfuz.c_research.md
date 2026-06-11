# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/sigfuz.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/sigfuz.c`
Purpose: TM-aware signal fuzzer that mutates signal contexts and TM state randomly to look for kernel crashes rather than functional mismatches. Important symbols: option flags `ARG_*`, `mess_with_tm()`, `trap_signal_handler()`, random corruption of `ucontext_t` and `uc_link`, and multi-threaded `sigfuz_test()` launching child processes. Dependencies: signals, `ucontext_t`, TM instructions, threads, `madvise`, and `utils.h`. Integration role: adversarial robustness test for signal delivery/sigreturn paths under malformed TM-related contexts. Risks/study notes: intentionally leaks/invalidates memory, relies on randomness and process churn, and explicitly states that success means “kernel didn’t crash,” not semantic correctness.
