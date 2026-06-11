# Research: sources/bpf-next/tools/testing/selftests/arm64/bti/test.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/bti/test.c`
Purpose: custom TAP-style BTI behavior test that invokes various stub functions through different indirect-branch trampolines and classifies `SIGILL` as expected or unexpected. Important symbols are the manual output helpers, `handler()`, `have_bti`, `__do_test()`, the `do_test` macro, and `start()` which parses `AT_HWCAP/AT_HWCAP2` from the initial stack. Integration role: main logic of the BTI suite, combining ELF BTI property, hardware capability detection, signal handling, and trampoline choice. Study note: expected-fault decisions are dynamically masked off when either the binary lacks BTI or hardware reports no BTI.
