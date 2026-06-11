# Research: sources/bpf-next/include/linux/ssb/ssb_driver_chipcommon.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_driver_chipcommon.h`
- Purpose / key symbols / deps: CHIPCOMMON core register map and helper API for SSB. Provides extensive register offsets/bitfields for clocks, GPIO, flash, OTP, JTAG, PMU, watchdog, and the `ssb_chipcommon`/`ssb_chipcommon_pmu` structs plus helper prototypes and access macros.
- Integration / risks / study notes: this is binary-tooling-relevant in the strongest sense: it is a hardware ABI map. Risks are revision-sensitive semantics embedded in macros/comments, numerous chip-specific constants, and the need to pair raw register ops with the right clock/PMU model before interpreting status or programming timings.
