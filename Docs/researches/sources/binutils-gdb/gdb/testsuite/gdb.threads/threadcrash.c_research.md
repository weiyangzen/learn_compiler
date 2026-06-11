# Research: sources/binutils-gdb/gdb/testsuite/gdb.threads/threadcrash.c

Source group: `group-000393-668188dee52e`
Grouped report: `Docs/researches/groups/group-000393-668188dee52e_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.threads/threadcrash.c`
Purpose: comprehensive crash/core target with threads in different end states: spinning, blocked in syscall, signal handler, and alt signal stack. Important symbols: `enum final_action`, `enum exec_location`, `job_description`, `global_barrier`, `setup_alt_stack`, `signal_handler`, `breakpt`, `crash_function`. Dependencies/role: heavy use of `pthread`, `sigaction`, `sigaltstack`, `pthread_kill`, `alarm`; designed so GDB can inspect stack/context variety at a breakpoint or after the forced crash. Risks/study notes: synchronization after the barrier is probabilistic (`sleep(MAIN_THREAD_DELAY)`), and signal-handler paths intentionally do work that would be unsafe in production but are acceptable for testing.
