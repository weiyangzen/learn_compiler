# Research: sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs_v6.c

Source group: `group-002200-c5824089c99e`
Grouped report: `Docs/researches/groups/group-002200-c5824089c99e_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/hfi_plat_bufs_v6.c`
- Purpose: implements detailed buffer-size formulas for v6-class decode/encode paths, including input/output sizes and multiple internal scratch/persist allocations.
- Important symbols: large macro set for line-buffer and metadata sizing; codec-specific helpers like `h264d_scratch_size()`, `hfi_iris2_h265d_non_comv_size()`, `calculate_enc_output_frame_size()`, `enc_scratch2_size()`; dispatch tables `dec_bufsize_ops` and `enc_bufsize_ops`; public `hfi_plat_bufreq_v6()`.
- Dependencies: uses `hfi.h`, `hfi_plat_bufs.h`, `helpers.h`, V4L2 pixel format constants, HFI buffer-type/version macros, and `venus_helper_get_framesz_raw()`.
- Integration role: platform `bufreq` backend for `hfi_plat_v6`, translating codec/session/runtime parameters into firmware buffer requirements used by decoder/encoder configuration.
- Risks and study notes: formulas are hardware-tuned and opaque, with heavy integer arithmetic and alignment dependencies; overflow risk is mostly mitigated by `u32` conventions but large 8K paths still deserve scrutiny. Behavior also depends on correct selection of UBWC/10-bit formats, split-mode, and pipe counts.
