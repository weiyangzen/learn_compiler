# Research: sources/bpf-next/drivers/cpufreq/speedstep-lib.c

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/speedstep-lib.c`
Purpose: shared library for old Intel SpeedStep drivers, covering CPU type detection and current/high/low frequency derivation from MSRs and trial transitions. Important symbols: `speedstep_get_frequency()`, `speedstep_detect_processor()`, `speedstep_get_freqs()`, plus helpers for Pentium III, Pentium M, Pentium 4, and Core frequency decoding; `relaxed_check` is optionally exposed by `CONFIG_X86_SPEEDSTEP_RELAXED_CAP_CHECK`. Integration/risk: exported GPL symbols are consumed by `speedstep-ich` and `speedstep-smi`; it mixes CPUID/MSR decoding with live state transitions under disabled preemption/IRQs, so wrong CPU classification or malformed MSR interpretation can misreport capability or latency. Study note: `speedstep_get_freqs()` is the central calibration path and is a good entry point for understanding how old cpufreq drivers discovered tables dynamically.
