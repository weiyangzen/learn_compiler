# Research: sources/bpf-next/drivers/remoteproc/omap_remoteproc.c

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/omap_remoteproc.c`
- Purpose: TI OMAP/DRA remoteproc driver for DSP/IPU cores, with mailbox kicks, boot register programming, internal memory mapping, optional timers/watchdog timers, runtime PM autosuspend, and system/runtime suspend coordination with remote firmware ACKs.
- Important symbols/config: `struct omap_rproc` holds mailbox, timers, boot data, mapped memories, reset/clock/PM state; `omap_rproc_enable_timers()`/`disable_timers()` acquire and manage DMTimer instances from DT phandles; `omap_rproc_mbox_callback()` handles virtqueue kicks plus control messages from `omap_remoteproc.h`; `_omap_rproc_suspend/resume()` perform remote-assisted suspend and optional IOMMU domain deactivate/activate.
- Dependencies/integration: relies on `firmware-name`, optional `ti,bootreg`, named internal memories from SoC match data, `ti,timers` and optionally `ti,watchdog-timers`, mailbox channel 0, runtime PM, reset array, reserved memory, and OMAP IOMMU/runtime clock support.
- Risks/study notes: PM logic is stateful and subtle: runtime suspend requires remote standby detection, suspend ACK, reset assert, timer stop, and maybe IOMMU deactivate; mailbox payloads mix vring indices with high-value control codes; watchdog timer support is compile-time gated by `CONFIG_OMAP_REMOTEPROC_WATCHDOG`.
