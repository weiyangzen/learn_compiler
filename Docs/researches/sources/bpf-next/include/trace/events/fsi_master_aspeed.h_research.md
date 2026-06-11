# Research: sources/bpf-next/include/trace/events/fsi_master_aspeed.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsi_master_aspeed.h`
- Purpose: Aspeed FSI master tracepoints focused on OPB bus accesses, error registers, and CFAM reset start/end.
- Important symbols/config: `fsi_master_aspeed_opb_read`, `_write`, `_error`, `_cfam_reset`; fields expose OPB address/value/size plus controller status and IRQ status registers.
- Dependencies/integration: transport-specific to the Aspeed FSI master implementation; complements generic `fsi.h` by exposing underlying OPB bridge behavior.
- Risks/study notes: useful only with knowledge of Aspeed status/IRQ bit meanings, which are not defined here; trace output is register-centric. Study alongside the driver’s error-handling path.
