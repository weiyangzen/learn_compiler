# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-ctrl.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-ctrl.c`
- Purpose: low-level USB control-message layer plus video-mode selection for Nala/Timon/Kiara camera families.
- Important symbols: `recv_control_msg()`, `send_control_msg()`, `send_video_command()` wrap vendor USB requests; `set_video_mode_{Nala,Timon,Kiara}()` choose table entries and populate `pdev` state; `pwc_set_video_mode()` is the shared frontend; `pwc_get_fps*()` enumerate supported frame rates; helpers get/set 8/16-bit controls and power/LED state.
- Dependencies: USB core, codec tables from `pwc-nala.h`, `pwc-timon.h`, `pwc-kiara.h`, decompressor init hooks `pwc_dec1_init()` / `pwc_dec23_init()`, and many request/formatter macros from unseen `pwc.h`.
- Integration role: central hardware programming layer used by probe, control handling, and stream startup.
- Risks: table-driven mode selection is sensitive to correct bounds and camera family classification; some error handling only logs; Nala frame-rate mapping is coarse and clamps unsupported requests.
- Study notes: the `mode[]` blobs are ABI-relevant camera command payloads; `frame_size`, `vbandlength`, `valternate`, and `pixfmt` are derived here and consumed widely elsewhere.
