# Research: sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.c

Source group: `group-001615-2219647882ab`
Grouped report: `Docs/researches/groups/group-001615-2219647882ab_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/cdns-mhdp8546-core.c`
- Purpose: main Cadence MHDP8546 DisplayPort bridge driver, covering firmware/mailbox transport, AUX/DPCD access, HPD/event handling, EDID, link training, video framer programming, DRM bridge lifecycle, probe/remove.
- Important symbols/config: mailbox helpers (`cdns_mhdp_mailbox_*`), register read/write over firmware mailbox, firmware boot via `request_firmware_nowait()`, link-training stages `cdns_mhdp_link_training_cr()` / `_channel_eq()`, bridge funcs with HPD/EDID/detect support, work items for HPD and forced modeset retry.
- Dependencies/integration: DRM DP helper/AUX/EDID/HDCP helpers, generic PHY with DP configure opts, firmware loader, runtime PM, optional platform info/ops, threaded IRQ, asynchronous firmware activation before bridge hotplug reporting.
- Risks/study notes: driver correctness depends heavily on mailbox protocol ordering and locking via `mbox_mutex`; HPD/attach/FW races are explicitly managed with `start_lock` and comments indicate unresolved complexity; link training downgrades rate/lanes dynamically, so failures may reflect PHY caps, sink caps, or mailbox/FW regressions.
