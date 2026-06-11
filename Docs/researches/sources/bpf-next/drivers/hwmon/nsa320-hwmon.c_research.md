# Research: sources/bpf-next/drivers/hwmon/nsa320-hwmon.c

Source group: `group-001892-da64fe7972dd`
Grouped report: `Docs/researches/groups/group-001892-da64fe7972dd_research.md`

## `sources/bpf-next/drivers/hwmon/nsa320-hwmon.c`
- Purpose: board-specific hwmon driver for ZyXEL NSA320 MCU-based temperature and fan telemetry, using GPIO bit-banging rather than a standard bus controller.
- Important symbols: `struct nsa320_hwmon` caches GPIO descriptors and one-second data cache; `nsa320_hwmon_update()` clocks a 32-bit word out of the Holtek MCU, validates `MAGIC_NUMBER`, and caches the raw packet.
- Configuration/dependencies: requires DT-compatible `zyxel,nsa320-mcu` and three GPIOs named `act`, `clk`, `data`. Attributes are simple labels plus `temp1_input` and `fan1_input`.
- Integration role: exposes a tiny platform-specific monitoring ABI for a NAS board whose firmware-provided MCU protocol is not otherwise discoverable.
- Risks: timing is critical and hardcoded (`msleep(100)` plus per-bit `usleep_range(100,200)`), so portability to clones or future MCU revisions is limited; failed reads return negative values stored in a signed 32-bit variable that otherwise carries unsigned packed data.
- Study notes: useful as a minimal example of GPIO-serialized sensor transport and simple jiffies-based caching.
