# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro.h

Source group: `group-002224-727c11557760`
Grouped report: `Docs/researches/groups/group-002224-727c11557760_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro.h`
Core public header for the Hantro VPU driver family. It defines the driver object model shared across probe/runtime code, codec backends, and post-processing.

- Key types:
  - `struct hantro_variant`: per-SoC/per-core capabilities and hooks, including register offsets, supported formats, clocks/IRQs/register ranges, codec ops, postproc ops, and flags like `double_buffer`, `legacy_regs`, `late_postproc`.
  - `struct hantro_dev`: global device state for one probed VPU instance, with V4L2/media-device objects, mapped register bases, clocks/resets, mutex/spinlock, and watchdog work.
  - `struct hantro_ctx`: per-filehandle/job context, carrying active formats, controls, codec-private unions (`h264_dec`, `hevc_dec`, `vp8_dec`, `vp9_dec`, `av1_dec`), bit depth, and postproc state.
  - `struct hantro_fmt`: format table entry tying FourCC to codec mode, frame-size range, encoder format enum, and postproc/depth requirements.
  - `struct hantro_decoded_buffer`: capture buffer extension for decoded-frame metadata used by VP9/AV1 reference management.
- Inline helpers centralize register I/O:
  - `vepu_*` for encoder registers, `vdpu_*` for decoder registers.
  - `hantro_reg_write*()` apply masked field writes via `struct hantro_reg`.
  - `hantro_get_src_buf()`, `hantro_get_dst_buf()`, `hantro_get_dec_buf_addr()` bridge V4L2 mem2mem queues and DMA addresses.
- Dependencies:
  - Linux platform/clock/reset APIs.
  - V4L2 core, controls, mem2mem, media graph, videobuf2 DMA-contig.
  - Internal ABI from `hantro_hw.h`.
- Integration role:
  - This is the contract surface between platform glue (`hantro_drv.c`), codec implementations, and register-description headers.
- Risks/study notes:
  - `hantro_write_addr()` only writes low 32 bits of DMA addresses, matching later 32-bit DMA-mask assumptions.
  - `hanto_postproc_enum_framesizes()` is misspelled in the declaration; callers must use the typoed symbol.
  - Bitfield flags in `struct hantro_variant` materially change control flow (`late_postproc`, `legacy_regs`, `shared_devices`), so variant definitions are critical follow-up reading.
