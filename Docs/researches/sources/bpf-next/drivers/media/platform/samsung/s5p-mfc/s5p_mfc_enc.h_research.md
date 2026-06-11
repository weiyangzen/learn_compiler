# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_enc.h

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_enc.h`
Thin public header for the encoder half of the driver. It exposes the encoder codec ops, vb2 ops, V4L2 ioctl table, control setup/teardown, and default-format initialization through `get_enc_*`, `s5p_mfc_enc_ctrls_setup()`, `s5p_mfc_enc_ctrls_delete()`, and `s5p_mfc_enc_init()`. Integration role is purely interface definition for other MFC core files; risk is low, but it depends on opaque `struct s5p_mfc_ctx`/`struct s5p_mfc_codec_ops` declarations from unseen headers.
