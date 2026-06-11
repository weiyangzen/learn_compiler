# Research: sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611uxc.c

Source group: `group-001617-f6e73038ffc3`
Grouped report: `Docs/researches/groups/group-001617-f6e73038ffc3_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611uxc.c`
- Purpose: LT9611UXC DSI-to-HDMI bridge driver with firmware-version gating, optional firmware update through sysfs, HPD/EDID interrupt handling, and basic HDMI audio support.
- Important symbols/config: `FW_FILE` is `lt9611uxc_fw.bin`; `ocm_lock` gates register access by stopping the on-chip MCU; `wq` and `work` coordinate EDID-ready and HPD-notify events; `lt9611uxc_modes[]` is a whitelist of supported output modes.
- Core flow: probe sets up regmap, DT, GPIOs, regulators, reset, reads chip revision and firmware version, optionally forces firmware update if version is zero, requests IRQ, advertises bridge ops, attaches one or two DSI devices, and adds sysfs `lt9611uxc_firmware`. Mode programming only writes timing registers in `mode_set()`.
- Dependencies/integration: regmap, firmware loader, threaded IRQ, workqueue, waitqueue for EDID readiness, MIPI DSI host attach, DRM HDMI audio helper notification on HPD.
- Risks: `lt9611uxc_firmware_update()` appears to invert verification logic: `!memcmp(...)` means buffers match, but the code reports update failure in that case. `lt9611uxc_get_edid_block()` always returns `0` even if `regmap_noinc_read()` fails. EDID wait state is edge-driven and not obviously reset before each read.
- Study notes: HPD support depends on firmware version (`>= 0x40`). This driver is more firmware-dependent than `lt9611.c`; many behaviors are delegated to resident firmware rather than programmed inline.
