# Research: sources/bpf-next/drivers/staging/media/meson/vdec/codec_h264.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/codec_h264.c`
- Purpose: H.264 codec backend for the Meson VDEC_1 firmware interface. It loads extended firmware, allocates work buffers, interprets scratch-register protocol, reports source changes, and returns decoded buffers.
- Important symbols/config: fixed buffer sizes (`SIZE_EXT_FW`, `SIZE_WORKSPACE`, `SIZE_SEI`), firmware mailbox command IDs (`CMD_SRC_CHANGE`, `CMD_FRAMES_READY`, etc.), `eos_sequence` used for drain, `codec_h264_resume()` which allocates MV-reference memory based on parsed macroblock dimensions and `max_refs`.
- Dependencies/integration: plugs into `struct amvdec_codec_ops`; relies on DOS scratch registers from `dos_regs.h` and helper APIs like `amvdec_src_change()`, `amvdec_dst_buf_done_idx()`, `amvdec_set_canvases()`.
- Risks: `codec_h264_start()` leaks `workspace_vaddr` if SEI allocation fails. `codec_h264_resume()` allocates `ref_vaddr` without freeing an earlier allocation, so repeated resume/source-change cycles can leak. Buffer and aspect-ratio parsing fully trust firmware scratch contents.
- Study notes: the firmware owns most decode state; the host-side code mainly allocates memory, translates scratch registers, and matches decoded frames back to vb2 buffers via offsets.
