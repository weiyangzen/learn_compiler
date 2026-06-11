# Research: sources/bpf-next/drivers/media/Kconfig

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/Kconfig`
- Purpose: top-level media subsystem configuration menu; gates media core APIs, driver classes, ancillary subdrivers, and subtrees.
- Important symbols/config: `MEDIA_SUPPORT`, `MEDIA_SUPPORT_FILTER`, `MEDIA_SUBDRV_AUTOSELECT`, device-type booleans like `MEDIA_CAMERA_SUPPORT`, core toggles `VIDEO_DEV`, `MEDIA_CONTROLLER`, `DVB_CORE`, and `MEDIA_HIDE_ANCILLARY_SUBDRV`.
- Dependencies/integration: sources RC/CEC Kconfig before `MEDIA_SUPPORT`, then conditionally includes V4L2, MC, DVB, driver-class, and ancillary-driver Kconfigs; defaults wire high-level device-type selections into core API enablement.
- Risks/study notes: config visibility is intentionally filtered, so missing drivers may be a menu-filter issue rather than build breakage; `MEDIA_SUPPORT_FILTER` materially changes what users see and what core pieces default on.
