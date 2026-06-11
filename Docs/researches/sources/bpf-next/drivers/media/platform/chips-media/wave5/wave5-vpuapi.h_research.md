# Research: sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.h

Source group: `group-002185-a4de3cbe201c`
Grouped report: `Docs/researches/groups/group-002185-a4de3cbe201c_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/wave5/wave5-vpuapi.h`
- Core API/type header for the Wave5 stack: instance/device structures, codec enums, buffer/frame metadata, encoder/decoder parameter structs, and exported wrapper prototypes.
- Key symbols: `enum vpu_instance_state`, `enum wave_std`, `struct frame_buffer`, `struct dec_output_info`, `struct enc_wave_param`, `struct enc_open_param`, `struct enc_output_info`, `struct vpu_device`, `struct vpu_instance`.
- Dependencies: kernel kfifo/idr/genalloc, V4L2 device/m2m/control headers, error/config/VDI headers.
- Integration role: shared contract across platform driver, encoder/decoder front-ends, and backend register programming code; most ABI-relevant sizing/alignment rules live here.
- Visible risks: `vpu_instance` carries many mutable fields updated across ioctl, streaming, IRQ, and PM paths, but only some have dedicated locks; comment says `state_spinlock` protects state, yet shown code mostly updates `state` without using it.
- Study notes: read this header first when mapping field ownership; encoder-specific state sits partly in top-level `vpu_instance` and partly in `codec_info->enc_info`.
