# Research: sources/bpf-next/tools/objtool/signal.c

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/signal.c`
- Purpose: installs alternate signal stack and crash handler to report objtool stack overflows/crashes more reliably.
- Important symbols: `is_stack_overflow()`, `signal_handler()`, `read_stack_limit()`, `init_signal_handler()`.
- Dependencies: POSIX signals, `/proc/self/maps`, rlimits, objtool warning globals.
- Integration role: early runtime hardening used by `main()` before deeper analysis begins.
- Risks/study notes: stack-overflow detection assumes a single 4 KiB guard page below computed limit; handler uses async-signal-unsafe functions before final `write()` in a few places only indirectly avoided.
