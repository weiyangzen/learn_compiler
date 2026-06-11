# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v6.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v6.h`
v6-specific constants and helpers for macroblock/LCU geometry, motion-vector sizing, and encoder parameter limits. Macros like `MB_WIDTH`, `MB_HEIGHT`, `S5P_MFC_DEC_MV_SIZE`, and `s5p_mfc_dec_hevc_mv_size` are used extensively in the v6 backend’s memory calculations. Integration role is support glue for `s5p_mfc_opr_v6.c`; risk is mainly that these formulas are part of the hardware contract, so mistakes propagate into DMA layout bugs.
