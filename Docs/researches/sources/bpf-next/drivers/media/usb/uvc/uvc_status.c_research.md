# Research: sources/bpf-next/drivers/media/usb/uvc/uvc_status.c

Source group: `group-002270-5c21896a6431`
Grouped report: `Docs/researches/groups/group-002270-5c21896a6431_research.md`

## `sources/bpf-next/drivers/media/usb/uvc/uvc_status.c`
Purpose: handles the UVC interrupt/status endpoint and optional camera-button input reporting. Key paths are `uvc_status_complete()` for URB completion dispatch, `uvc_event_streaming()`/`uvc_event_control()` for event decoding, and the lifecycle/refcount pair `uvc_status_get()`/`uvc_status_put()` around `uvc_status_start()`/`uvc_status_stop()`. Dependencies are Linux USB, input, workqueue, and memory-ordering primitives; `CONFIG_USB_VIDEO_CLASS_INPUT_EVDEV` gates the evdev button device, and control events hand off into `uvc_ctrl_status_event_async()`/`uvc_ctrl_status_event()`. Integration-wise this is the power-managed side channel for control-change notifications and camera trigger buttons. Risks/study notes: event parsing is length-sensitive, only value-change control events are acted on, and the `flush_status` plus `cancel_work_sync()`/`usb_kill_urb()` sequence is a deliberate race-avoidance protocol worth tracing with `dev->async_ctrl`.
