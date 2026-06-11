# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_opr_v5.h`
v5-specific helper header defining shared-memory offsets in `enum MFC_SHM_OFS` and exporting `s5p_mfc_init_hw_ops_v5()`. The enum is operationally important because v5 encode/decode setup writes many controls through these offsets instead of dedicated registers. Study note: the comments mark whether an offset is decoder (`D`), encoder (`E`), or common (`C`), which is useful when following `s5p_mfc_set_enc_params_*()`.
