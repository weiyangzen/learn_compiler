# Research: sources/bpf-next/drivers/mmc/core/mmc.c

Source group: `group-002314-d81c95cdf183`
Grouped report: `Docs/researches/groups/group-002314-d81c95cdf183_research.md`

## `sources/bpf-next/drivers/mmc/core/mmc.c`
- Purpose: core MMC/eMMC card bring-up, EXT_CSD/CSD/CID decoding, timing/bus-width/signal-voltage selection, sysfs attribute export, suspend/resume/shutdown, cache/CMDQ/HPI enablement, and bus-ops wiring.
- Important symbols/configuration: `mmc_init_card()` is the central init state machine; `mmc_decode_cid()`, `mmc_decode_csd()`, `mmc_decode_ext_csd()` populate `struct mmc_card`; `mmc_select_timing()` chooses HS/HS200/HS400/HS400ES; `mmc_select_bus_width()`, `mmc_select_powerclass()`, `mmc_set_bus_speed()` finish interface setup; `mmc_ops` binds detect/suspend/resume/reset/cache/undervoltage callbacks; sysfs is built from `MMC_DEV_ATTR(...)` plus `mmc_std_attrs`.
- Dependencies: relies heavily on `mmc_ops.c` helpers (`mmc_switch`, `mmc_get_ext_csd`, `mmc_send_*`, tuning/bus-test helpers), host controller callbacks in `host->ops`, quirks from `mmc_fixup_device()`, DT property `broken-hpi`, runtime PM, and power-sequence/reset helpers.
- Integration role: this is the MMC core’s policy layer between low-level command helpers and higher block/driver layers. `mmc_attach_mmc()` probes the device and publishes the card after successful init.
- Risks: revision-specific EXT_CSD handling is dense and easy to regress; multiple fallback paths treat `-EBADMSG` specially; bus-width validation may depend on either bus-test commands or EXT_CSD rereads; date correction logic is revision-sensitive; cache/CMDQ/HPI enabling changes persistent card state and must match host capability.
- Study notes: read `mmc_init_card()` top-to-bottom first, then map each helper it calls; the most important subflows are “decode registers”, “select timing”, and “power-management/shutdown”.
