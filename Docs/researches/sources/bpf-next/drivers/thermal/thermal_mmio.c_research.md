# Research: sources/bpf-next/drivers/thermal/thermal_mmio.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/thermal_mmio.c`
- Purpose: minimal thermal driver reading a temperature value directly from MMIO.
- Important symbols: `struct thermal_mmio`, `thermal_mmio_get_temperature()`, `thermal_mmio_probe()`, `al_thermal_init()`, OF match `"amazon,al-thermal"`.
- Dependencies: platform MMIO resource mapping, thermal OF zone registration, optional per-compatible init callback from `.data`.
- Integration role: generic wrapper for simple sensors where temperature is a masked MMIO register multiplied by a factor; currently only the Amazon AL implementation is wired in and uses `readb`, `mask=0xff`, `factor=1000`.
- Risks: no polling/trip programming logic beyond thermal core defaults; factor/mask correctness is entirely compatible-specific, and the driver logs the current temperature without validating whether the reading is sensible.
- Study notes: good example of the smallest possible thermal-zone provider.
