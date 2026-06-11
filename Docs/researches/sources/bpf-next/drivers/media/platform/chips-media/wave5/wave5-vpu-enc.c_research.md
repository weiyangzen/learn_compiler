# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu-enc.c

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpu-enc.c`
- V4L2 mem2mem encoder front-end for Wave5: defines supported raw/codec formats, V4L2 ioctl/vb2/m2m hooks, control handling, stream lifecycle, and per-frame encode submission/completion.
- Key symbols: `enc_frmsize`, `enc_fmt_list`, `switch_state()`, `start_encode()`, `wave5_vpu_enc_finish_encode()`, `wave5_set_enc_openparam()`, `initialize_sequence()`, `prepare_fb()`, `wave5_vpu_enc_device_run()`, `wave5_vpu_open_enc()`.
- Dependencies: V4L2 mem2mem/vb2 DMA-contig APIs, runtime PM, helper functions from `wave5-helper.h`, firmware-facing wrappers from `wave5-vpuapi.*`, and backend commands from `wave5.h`.
- Integration role: translates userspace format/crop/rate/codec controls into `vpu_instance` fields and `enc_open_param`/`enc_param`; manages source/destination buffer ownership across firmware queueing and completion IRQs.
- Visible risks: `wave5_vpu_enc_enum_framesizes()` always returns codec step sizes even for raw formats; `V4L2_CID_HFLIP`/`VFLIP` use `|=` so flip bits can accumulate and may not clear cleanly; `prepare_fb()` frees encode framebuffers via `wave5_vpu_dec_reset_framebuffer()`, which works only because storage is shared and naming is misleading.
- Study notes: the critical path is `start_streaming(output)->enc_open`, then when both queues stream `initialize_sequence()->prepare_fb()->PIC_RUN`; per-frame completion matches source buffers by firmware-returned `enc_src_idx`, not by ready queue position.
