# Research: sources/bpf-next/tools/testing/selftests/powerpc/signal/sig_sc_double_restart.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/signal/sig_sc_double_restart.c`
Purpose: regression test for double syscall restart on PowerPC signal handling. It uses handcrafted `raw_read()` assembly so a double-restart bug moves execution before the `sc` and returns `-ENOANO`, then orchestrates nested `SIGUSR1`/`SIGUSR2` delivery during a blocking read on fd 512 (to make `ERESTARTSYS` value visible). Dependencies: raw syscall ABI knowledge, signals with `SA_RESTART`, pipes, fork, and `utils.h`. Integration role: encodes a historical kernel bug scenario precisely enough to detect incorrect NIP retreat. Risks/study notes: timing uses `usleep()` hacks to get the reader blocked; the magic fd 512 and `ENOANO` sentinel are deliberate and worth preserving when studying the failure model.
