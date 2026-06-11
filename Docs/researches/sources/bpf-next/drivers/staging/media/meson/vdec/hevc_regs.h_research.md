# Research: sources/bpf-next/drivers/staging/media/meson/vdec/hevc_regs.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/hevc_regs.h`
- Purpose: register map for the HEVC/VP9 decode engine, parser, motion prediction, deblock, SAO, MMU headers, and associated scratch/mailbox registers.
- Important symbols/config: `HEVC_ASSIST_SCRATCH_*`, parser registers, `HEVC_MPRED_*`, `HEVCD_MPP_ANC2AXI_*`, `HEVC_DBLK_*`, `HEVC_SAO_*`, and MMU-related registers.
- Dependencies/integration: shared by `codec_hevc_common.c`, `codec_vp9.c`, and likely HEVC-specific backend code not shown.
- Study notes: this header is the hardware contract; codec files build their mailbox protocols by overlaying semantic names on these addresses.
