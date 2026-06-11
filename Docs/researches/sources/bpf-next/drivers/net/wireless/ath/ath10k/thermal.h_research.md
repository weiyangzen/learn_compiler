# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.h

Source group: `group-002725-f57661aae9f0`
Grouped report: `Docs/researches/groups/group-002725-f57661aae9f0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/thermal.h`
- Purpose: thermal constants, state struct, and feature-gated declarations.
- Important symbols: timeout/default constants and `struct ath10k_thermal` with cooling device, completion, throttle state, quiet period, and latest temperature.
- Configuration: real APIs exist only when thermal support is reachable; otherwise inline stubs are provided.
- Dependencies: Linux thermal config macros and ath10k types.
- Integration role: shared storage embedded in `struct ath10k` and the public interface used by core/WMI event paths.
- Risks/study notes: the include guard is `_THERMAL_`, which is generic and could theoretically collide more easily than a project-specific macro.
