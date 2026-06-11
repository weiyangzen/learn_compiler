# Research: sources/bpf-next/drivers/mfd/cs42l43-sdw.c

Source group: `group-002286-356903f1fb94`
Grouped report: `Docs/researches/groups/group-002286-356903f1fb94_research.md`

## `sources/bpf-next/drivers/mfd/cs42l43-sdw.c`

- Purpose: SoundWire frontend for CS42L43/CS42L43B, adding bus property negotiation, attach/detach tracking, and a SoundWire-specific regmap before invoking the common core.
- Important symbols/configuration: `cs42l43_sdw_regmap` is little-endian, unlike the I2C version; `cs42l43_read_prop()` advertises 4 source ports and 3 sink ports with up to 24-bit words, paging, wake capability, and the parity quirk; `cs42l43_sdw_update_status()` maintains `attached` state and completion objects; `cs42l43_sdw_bus_config()` caches half the current data-rate frequency into `sdw_freq` and blocks changes while the PLL is active.
- Dependencies/integration: depends on SoundWire core APIs (`sdw_*`), the shared CS42L43 core header, and the common `cs42l43_dev_probe()` path; interrupt handling is split between regmap-IRQ in the core and `cs42l43_sdw_interrupt()` for extra Cirrus GEN_INT cleanup.
- Risks: several `sdw_write_no_pm()`/`sdw_read_no_pm()` results are ignored, so bus-side failures during attach/interrupt cleanup may go unnoticed; transport endianness differences mean using the wrong regmap config would be fatal.
- Study notes: attach/detach completions are central to the common core’s reset/firmware state machine; this file provides the synchronization that `cs42l43.c` waits on.
