# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec.c

Source group: `group-003339-9e3bfd5802fe`
Grouped report: `Docs/researches/groups/group-003339-9e3bfd5802fe_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec.c`
- Purpose: main mem2mem V4L2 driver. It owns session lifecycle, vb2 queues, format negotiation, power sequencing, parser scheduling, IRQ dispatch, source-change/EOS handling, and device registration.
- Important symbols/config: `SIZE_VIFIFO` 16 MiB bitstream ring; `struct vb2_ops vdec_vb2_ops`; `vdec_start_streaming()` allocates VIFIFO and powers on the chosen backend; `vdec_decoder_cmd()` implements drain/stop; `vdec_probe()` wires clocks, resets, IRQs, parser init, and the video device.
- Dependencies/integration: selects `fmt_out->vdec_ops` and `fmt_out->codec_ops` from platform tables; depends heavily on `esparser`, `vdec_helpers`, vb2/v4l2-m2m, Meson canvas, clocks, and DT-based platform matching.
- Risks: only one active session is supported via `core->cur_sess`; additional opens can queue formats but streaming returns `-EBUSY`. In `vdec_try_fmt_common()`, YUV420 capture plane 2 gets `sizeimage = output_size / 2`, which looks inconsistent with plane 1 and likely overallocates. Error handling assumes codec private memory is plain `kfree()`-able after `codec_ops->stop()`.
- Study notes: the runtime state machine is `STOPPED -> INIT -> RUNNING -> NEEDS_RESUME`. Source-change recovery is split between the core (`STATUS_NEEDS_RESUME`, event emission) and codec-specific `resume()` implementations.
