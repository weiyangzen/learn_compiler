# Research: sources/bpf-next/drivers/staging/media/meson/vdec/dos_regs.h

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/dos_regs.h`
- Purpose: register map for the legacy DOS/VDEC_1 decode block, including firmware scratch registers, VIFIFO controls, parser-related DOS controls, and reset/power registers.
- Important symbols/config: `AV_SCRATCH_*`, `POWER_CTL_VLD`, `VLD_MEM_VIFIFO_*`, `ASSIST_MBOX1_*`, `DOS_SW_RESET*`, `DOS_MEM_PD_VDEC`.
- Dependencies/integration: shared by VDEC_1 core code and MPEG/H.264 backends.
- Study notes: many codec files alias these generic scratch registers to codec-specific semantics.
