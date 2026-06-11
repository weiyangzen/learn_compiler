# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/sdio.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/sdio.c`
- Purpose: SDIO transport glue that exposes bus read/write/power ops to wlcore and instantiates the appropriate platform child device from an SDIO function.
- Important symbols/configuration: `sdio_ops` provides `.read/.write/.power/.set_block_size`; module param `dump` enables raw transfer hex dumps. OF match data selects family-specific firmware/NVS defaults (`wl127x`, `wl128x`, `wl18xx`).
- Dependencies: Linux SDIO/MMC stack, runtime PM for card power, OF IRQ parsing, and `platform_device_*` APIs. Reads/writes special-case `HW_ACCESS_ELP_CTRL_REG` via function 0.
- Integration role: bridge layer between bus enumeration and the generic wlcore platform driver. It packages IRQ and wakeirq resources plus `wlcore_platdev_data`.
- Risks: power-on uses `mmc_hw_reset()` unconditionally to guarantee a power cycle for firmware programming; that is transport-critical behavior. Family detection uses SDIO revision to distinguish wl18xx from wl12xx because device IDs collide.
- Study notes: `wl1271_suspend()` only negotiates MMC keep-power for WoWLAN; actual WLAN suspend/resume logic lives in core `main.c`.
