# Research: sources/bpf-next/sound/soc/fsl/fsl_rpmsg.h

Source group: `group-004353-e05e800aaf80`
Grouped report: `Docs/researches/groups/group-004353-e05e800aaf80_research.md`

## `sources/bpf-next/sound/soc/fsl/fsl_rpmsg.h`
- Purpose: private data definitions for the rpmsg audio DAI wrapper.
- Important symbols/config: `fsl_rpmsg_soc_data` carries per-compatible ALSA rate/format masks; `struct fsl_rpmsg` stores optional clocks, active `mclk` stream bitmap, optional child sound-card platform device pointer, low-power-audio flags, and preallocated buffer sizes.
- Dependencies/integration: included by `fsl_rpmsg.c`; ties together clock-management state with SoC capability selection.
- Risks/study notes: the header is small but semantically important because `mclk_streams` gates per-stream clock lifetimes and `buffer_size[]` drives memory footprint decisions made at probe time.
