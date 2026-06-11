# Research: sources/bpf-next/drivers/hwmon/as370-hwmon.c

Source group: `group-001880-d718994f92b1`
Grouped report: `Docs/researches/groups/group-001880-d718994f92b1_research.md`

## `sources/bpf-next/drivers/hwmon/as370-hwmon.c`
- Purpose: very small platform `hwmon` driver for the Synaptics AS370 on-chip PVT block, exporting only temperature input.
- Important symbols: `CTRL`/`STS` register definitions, `init_pvt()`, and `as370_hwmon_read()`.
- Integration role: probe maps one MMIO resource, runs a fixed init sequence (`PD`, `T_SEL`, `EN` toggling), then registers a single-channel hwmon device via `devm_hwmon_device_register_with_info()`.
- Dependencies: platform bus, OF match `"syna,as370-hwmon"`, relaxed MMIO access, hwmon core.
- Conversion/study notes: raw status bits `[11:0]` are converted to milli-Celsius with `DIV_ROUND_CLOSEST(val * 251802, 4096) - 85525`.
- Risks: the code ignores the `EOC` bit entirely and reads whatever is in `STS`; there is no runtime re-trigger or status validation beyond the one-time init.
