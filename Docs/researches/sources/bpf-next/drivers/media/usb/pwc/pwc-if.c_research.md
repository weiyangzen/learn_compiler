# Research: sources/bpf-next/drivers/media/usb/pwc/pwc-if.c

Source group: `group-002267-88f708c8bda1`
Grouped report: `Docs/researches/groups/group-002267-88f708c8bda1_research.md`

## `sources/bpf-next/drivers/media/usb/pwc/pwc-if.c`
- Purpose: USB transport, probe/disconnect handling, vb2 queue operations, isochronous URB streaming, and top-level video-device registration for `pwc`.
- Important symbols: `pwc_device_table` and `pwc_driver`; URB helpers `pwc_alloc_urb_buffer()` / `pwc_free_urb_buffer()`; frame assembler `pwc_isoc_handler()`; stream lifecycle `pwc_isoc_init()` / `pwc_isoc_cleanup()`; vb2 ops `queue_setup`, `buffer_*`, `start_streaming`, `stop_streaming`; USB entry points `usb_pwc_probe()` and `usb_pwc_disconnect()`.
- Dependencies: USB core, DMA mapping, vb2/v4l2 core, control layer (`pwc_set_video_mode`, `pwc_init_controls`, `pwc_camera_power`, `pwc_set_leds`), decompression frontend, optional input subsystem.
- Integration role: this is the driver backbone: detects supported hardware, allocates `struct pwc_device`, sets formats/controls, registers V4L2, gathers isochronous payloads into frame buffers, and handles disconnect.
- Risks: large probe switch is tableless and easy to drift; `usb_pwc_probe()` in this subset never calls `usb_set_intfdata()`, while disconnect expects `usb_get_intfdata(intf)`, which is a notable lifetime/integration concern unless done elsewhere off-screen; URB callback error recovery is best-effort and drops frames after repeated faults.
- Study notes: streaming path assembles raw frame payloads first, then decompression happens later in `buffer_finish`; compressed/uncompressed frame format assumptions flow from `pwc_set_video_mode()`.
