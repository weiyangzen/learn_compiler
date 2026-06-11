# Research: sources/bpf-next/drivers/media/usb/au0828/au0828-core.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/au0828/au0828-core.c`
- Purpose: AU0828 top-level USB driver core. It manages probe/disconnect, low-level bridge register access, media-device registration, suspend/resume orchestration, and global device lifetime.
- Important symbols: `au0828_readreg()` / `au0828_writereg()` over vendor USB control messages; `au0828_usb_probe()` and `au0828_usb_disconnect()`; media-controller helpers `au0828_media_device_init/register` and graph source arbitration callbacks under `CONFIG_MEDIA_CONTROLLER`.
- Dependencies/integration: coordinates I2C, analog V4L2, DVB, RC, and media-controller pieces. Probe initializes bridge power/GPIO/I2C/card setup before analog and DVB registration.
- Risks: media-controller source-sharing logic is nontrivial and stateful (`active_link`, owner/user/shareable semantics); regressions here would affect mixed audio/video/DVB use. Control-message receive path serializes on `dev->mutex`; callers must not bypass it.
- Study notes: interface 0 only is accepted; a high-speed USB check rejects slower links unless overridden by `disable_usb_speed_check`.
