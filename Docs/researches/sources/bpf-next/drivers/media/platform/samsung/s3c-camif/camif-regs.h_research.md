# Research: sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s3c-camif/camif-regs.h`
- Purpose: CAMIF register map and bitfield definitions, plus prototypes for the low-level hardware helpers.
- Important symbols: `S3C_CAMIF_REG_*`, `CISRCFMT_*`, `CIGCTRL_*`, `CITRGFMT_*`, `CICTRL_*`, `CISCCTRL_*`, `CIIMGCPT_*`, `CIIMGEFF_*`, and `camif_hw_get_status()`.
- Dependencies/integration: central contract between high-level capture logic and MMIO programming code.
- Risks/study notes: many macros are SoC-revision-specific and reused across codec/preview paths through computed offsets; small offset mistakes would misprogram another path. `CITRGFMT_ROT90_PR` exists, but no visible user in this subset.
