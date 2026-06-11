# Research: sources/bpf-next/arch/x86/include/asm/tsc.h

Source group: `group-000918-7af2c9107a6f`
Grouped report: `Docs/researches/groups/group-000918-7af2c9107a6f_research.md`

## `sources/bpf-next/arch/x86/include/asm/tsc.h`
Purpose: x86 Time Stamp Counter access and lifecycle declarations. It provides the low-level `rdtsc()` and `rdtsc_ordered()` inline readers plus calibration/stability interfaces.

Important symbols/configuration: `rdtsc()` is unordered except for compiler placement; `rdtsc_ordered()` uses `ALTERNATIVE_2` to prefer `rdtscp`, fall back to `lfence; rdtsc`, else raw `rdtsc`. `get_cycles()` returns 0 if TSC is unavailable. `CONFIG_X86_TSC` gates TSC-adjust verification helpers and `tsc_async_resets`.

Dependencies/integration: depends on asm register-packing helpers, CPU feature checks, and MSR/processor headers. This header is foundational for sched clock, tracing clocks, delay/calibration, and any cycle-based timing.

Risks/study notes: the ordered/unordered distinction is critical; misuse can produce non-monotonic observations across CPUs. `rdtsc_ordered()` clobbers `ecx` because `rdtscp` writes `TSC_AUX`, which inline-asm users must preserve. Stability helpers are only declared here; call sites need to handle compile-time stubs.
