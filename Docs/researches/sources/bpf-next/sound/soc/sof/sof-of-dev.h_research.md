# Research: sources/bpf-next/sound/soc/sof/sof-of-dev.h

Source group: `group-004393-3400a550854f`
Grouped report: `Docs/researches/groups/group-004393-3400a550854f_research.md`

## `sources/bpf-next/sound/soc/sof/sof-of-dev.h`
- Purpose: small interface header for OF-based SOF platform drivers.
- Important symbols/config: exposes `struct snd_sof_of_mach`, PM ops declaration, and `sof_of_probe/remove/shutdown()`.
- Dependencies/integration/risks: this header is purely glue; actual behavior lives in `sof-of-dev.c` and the SOF core device helpers.
