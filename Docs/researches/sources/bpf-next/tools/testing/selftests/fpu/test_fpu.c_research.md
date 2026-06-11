# Research: sources/bpf-next/tools/testing/selftests/fpu/test_fpu.c

Source group: `group-004616-2603ebd6e391`
Grouped report: `Docs/researches/groups/group-004616-2603ebd6e391_research.md`

## `sources/bpf-next/tools/testing/selftests/fpu/test_fpu.c`
Purpose: validates that kernel FPU use via the `test_fpu` helper does not corrupt userspace rounding mode or exception-mask state.

Important symbols/configuration: reads `/sys/kernel/debug/selftest_helpers/test_fpu` under default rounding, `FE_DOWNWARD`, and with all exceptions unmasked via `feenableexcept(FE_ALL_EXCEPT)`; checks `fegetround()` and `fegetexcept()` remain unchanged.

Dependencies: debugfs helper file from kernel module, libc fenv APIs.

Integration role: user-mode probe for kernel/user FPU context separation.

Risks: comments note that exception-mask tests can crash a misbehaving kernel. Output format is ad hoc (`[OK]`, `[FAIL]`, `[SKIP]`) rather than kselftest harness macros.

Study notes: the file is small but encodes a meaningful ABI expectation: kernel FP operations must preserve user FPU control state across syscalls.
