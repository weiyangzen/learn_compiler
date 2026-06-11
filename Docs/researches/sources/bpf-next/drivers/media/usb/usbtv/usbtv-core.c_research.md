# Research: sources/bpf-next/drivers/media/usb/usbtv/usbtv-core.c

Source group: `group-002269-bf8817ea13d2`
Grouped report: `Docs/researches/groups/group-002269-bf8817ea13d2_research.md`

## `sources/bpf-next/drivers/media/usb/usbtv/usbtv-core.c`
- Purpose: USB-driver entry point for `usbtv` and common vendor-register write helper.
- Important symbols/configuration: `usbtv_set_regs()` sends `USBTV_REQUEST_REG` vendor control writes; `usbtv_id_table` matches three supported device IDs; `module_usb_driver(usbtv_usb_driver)` registers probe/disconnect.
- Dependencies: USB core, `usbtv_video_init/free()`, `usbtv_audio_init/free()`, and V4L2 refcounting via `v4l2_device_get/put`.
- Integration role: `usbtv_probe()` validates the expected interface layout, computes `iso_size` from endpoint packet size/multiplier, allocates `struct usbtv`, then brings up video before audio; `usbtv_disconnect()` tears both down and hands final lifetime to the V4L2 device reference.
- Risks: probe assumes a very specific descriptor shape (`2` altsettings, `4` endpoints on altsetting `1`); partial-init error paths depend on V4L2 reference semantics and are easy to misread; only endpoint `0` of altsetting `1` is used for `iso_size`.
- Study notes: the “for simplicity we exploit the v4l2_device reference counting” comments explain why `usbtv` memory is not freed directly on disconnect/failure.
