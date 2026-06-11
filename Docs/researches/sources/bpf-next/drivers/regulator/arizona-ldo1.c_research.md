# Research: sources/bpf-next/drivers/regulator/arizona-ldo1.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/arizona-ldo1.c`
- LDO1 regulator driver for Wolfson/Cirrus Arizona and Madera audio codecs. It registers a single supply that often powers the codec’s own `DCVDD`.
- Important symbols are the two `regulator_desc`s (`arizona_ldo1_hc`, `arizona_ldo1`, plus `madera_ldo1`), the default `regulator_init_data` presets, and common setup in `arizona_ldo1_common_init()`.
- Dependencies: parent Arizona/Madera MFD core for `regmap`, platform data or OF child node parsing, optional `wlf,ldoena` GPIO, and the regulator core. Probe is forced synchronous, likely because codec power dependencies are early and tight.
- Integration role: the driver determines whether `DCVDD` is supplied internally or externally by inspecting consumer supply setup and `DCVDD-supply`; it then registers LDO1 with device-specific voltage constraints and publishes the result back to the parent (`external_dcvdd` / `internal_dcvdd` flags).
- Risks/quirks: GPIO acquisition intentionally avoids `devm` because it is taken from the parent device and manually released in `.remove`; high-current variants treat the top selector as a separate “high power” bit rather than a normal voltage code.
- Study notes: the file is less about raw regulator control and more about wiring the codec’s internal-vs-external core supply topology into the regulator framework.
