# Research: sources/bpf-next/drivers/cpufreq/speedstep-lib.h

Source group: `group-001219-832255e3876b`
Grouped report: `Docs/researches/groups/group-001219-832255e3876b_research.md`

## `sources/bpf-next/drivers/cpufreq/speedstep-lib.h`
Purpose: interface contract for the legacy SpeedStep library. Important symbols/configuration: `enum speedstep_processor`, state constants `SPEEDSTEP_HIGH`/`LOW`, and prototypes for `speedstep_detect_processor()`, `speedstep_get_frequency()`, and `speedstep_get_freqs()`. Integration/risk: this header is shared by multiple legacy drivers and implicitly requires enum/table sync with each module’s x86 ID matching; drift between callers and the library would break CPU detection assumptions. Study note: the enum distinguishes auto-detected SpeedStep-capable CPUs from CPU types supported only for frequency decoding.
