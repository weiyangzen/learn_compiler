# Research: sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a.h

Source group: `group-002221-2cc994e19f1f`
Grouped report: `Docs/researches/groups/group-002221-2cc994e19f1f_research.md`

## `sources/bpf-next/drivers/media/platform/ti/omap3isp/isph3a.h`
- Purpose: common H3A header for AEWB and AF statistic engines, mostly register/bitfield constants plus module init/cleanup prototypes.
- Important symbols/config: AEWB packet size and saturation limit, change flags, `ISPH3A_PCR_*` bit definitions, AF register masks/shifts such as `AF_PAXW`, `AF_PAXH`, `AF_COEF_MASK*`, and init/cleanup entry points for AEWB/AF.
- Dependencies: includes `linux/omap3isp.h` for userspace-facing configuration structs/constants referenced by implementation files.
- Integration role: provides the register vocabulary used by both `isph3a_aewb.c` and `isph3a_af.c`.
- Risks: mixes AEWB and AF macros in one header, so name collisions or semantic confusion are easy when editing. Some comments still refer to “changed registers” flags not visibly used in the provided subset.
- Study notes: AF register programming is coefficient-heavy and packed; the shift/mask macros here are necessary to decode the write sequences in the AF implementation.
