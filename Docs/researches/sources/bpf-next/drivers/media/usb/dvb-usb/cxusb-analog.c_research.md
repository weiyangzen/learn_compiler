# Research: sources/bpf-next/drivers/media/usb/dvb-usb/cxusb-analog.c

Source group: `group-002250-3365a0e19e20`
Grouped report: `Docs/researches/groups/group-002250-3365a0e19e20_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/cxusb-analog.c`
- Purpose: Medion MD95700 analog-side V4L2 implementation layered on the `cxusb` USB bridge. It exposes video/radio devices, manages vb2 capture buffers, parses BT.656-like isochronous video payloads from USB URBs, and coordinates tuner / decoder subdevices.
- Important symbols:
  - vb2 lifecycle: `cxusb_medion_v_queue_setup`, `cxusb_medion_v_buf_init`, `cxusb_medion_v_start_streaming`, `cxusb_medion_v_stop_streaming`, `cxusub_medion_v_buf_queue`, `cxdev_video_qops`.
  - URB pipeline: `cxusb_medion_v_complete`, `cxusb_medion_v_complete_work`, `cxusb_medion_v_complete_handle_urb`, `cxusb_medion_urbs_free`.
  - Aux buffer / frame assembly: `cxusb_auxbuf_*`, `cxusb_medion_v_process_auxbuf`, `cxusb_medion_copy_field`, `cxusb_medion_cf_ref_code` and helpers. These implement incremental parsing of BT.656 control words and field stitching into UYVY frames.
  - V4L2 ops: `cxusb_video_ioctl`, `cxusb_radio_ioctl`, `cxusb_video_fops`, `cxusb_radio_fops`.
  - Device registration: `cxusb_medion_register_analog_*`, `cxusb_medion_unregister_analog`, `cxusb_medion_analog_init`.
- Configuration / behavior:
  - Capture format is fixed to `V4L2_PIX_FMT_UYVY`; `bytesperline = width * 2`.
  - Default size starts at `320x240`; actual dimensions are negotiated through the `cx25840` subdev via `pad.set_fmt`.
  - Queue uses `vb2_vmalloc_memops`, `min_queued_buffers = 6`, and supports `MMAP`, `USERPTR`, `READ`, `DMABUF`.
  - Field order depends on analog standard: PAL/625 => `V4L2_FIELD_SEQ_TB`, NTSC/525 => `V4L2_FIELD_SEQ_BT`.
  - Inputs are hardcoded: TV tuner, Composite, S-Video, with corresponding `cx25840` routing values.
- Dependencies visible here:
  - USB/DVB core via `struct dvb_usb_device`, `cxusb_ctrl_msg`, `CMD_STREAMING_ON/OFF`.
  - V4L2 subdevices: `cx25840`, `tuner`, `tda9887` through `v4l2_subdev_call`.
  - vb2/v4l2 framework, workqueues, URB APIs, and BT.656-related constants from `cxusb.h`.
- Integration role:
  - Acts as the analog companion to `cxusb.c` Medion mode-switching logic.
  - Assumes `cxusb_medion_get/put` enforce analog/digital exclusivity before open/close and streaming.
  - Converts USB isochronous packets into userspace-visible V4L2 capture buffers and coordinates tuner/radio controls through subdevices.
- Risks / caveats:
  - The BT.656 parser is stateful and buffer-overwrite tolerant, but recovery is heuristic: auxbuf overwrite forces frame reset and may drop partial frames.
  - `cxusb_medion_v_complete_work` unlocks around URB kill via stop-streaming path; correctness depends on consistent lock discipline with `videodev->lock`.
  - Many features are explicitly incomplete: audio, radio completion, VBI, controls.
  - Error handling is often warn-and-continue, especially for subdev setup and init paths.
  - Analog init hardcodes tuner/I2C assumptions and Medion-specific pin config.
- Study notes:
  - Follow `cxusb_medion_v_process_auxbuf` first; it is the center of frame assembly.
  - Then trace `cxusb_medion_copy_field` plus the `cf_*`/`cs_*` helpers to understand control-word parsing and field transitions.
  - Registration/open/release paths show how analog mode is attached to the broader hybrid device lifecycle.
