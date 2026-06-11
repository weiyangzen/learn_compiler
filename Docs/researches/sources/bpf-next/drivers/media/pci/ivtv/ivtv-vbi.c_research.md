# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.c

Source group: `group-002168-e99dc1ff540f`
Grouped report: `Docs/researches/groups/group-002168-e99dc1ff540f_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-vbi.c`
- Purpose: VBI encode/decode, sliced/raw conversion, VBI reinsertion, and output-side WSS/VPS/closed-caption update handling.
- Important symbols: setters `ivtv_set_vps`, `ivtv_set_cc`, `ivtv_set_wss`; VBI writers `ivtv_write_vbi_from_user`, `ivtv_write_vbi`; converters `copy_vbi_data`, `ivtv_convert_ivtv_vbi`, `compress_raw_buf`, `compress_sliced_buf`; main processor `ivtv_process_vbi_data`; worker `ivtv_vbi_work_handler`.
- Dependencies: V4L2 sliced VBI structures, queue buffers, card output subdev (`SAA7127`), ioctl helper `ivtv_service2vbi`, and VBI state in `itv->vbi`.
- Integration role: transforms hardware/firmware VBI formats into V4L2-visible sliced/raw buffers and pushes outgoing VBI metadata to analog video output.
- Risks: multiple custom on-wire/container formats (`itv0`/`ITV0`, parity handling, SAV-based slicing) are encoded manually; buffer rewriting is endian/offset sensitive; payload queues for CC are bounded.
- Study notes: this file explains how VBI data moves between capture buffers, embedded MPEG private packets, decoder reinsertion, and analog output signaling.
