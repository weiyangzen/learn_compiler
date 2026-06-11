# Research: sources/bpf-next/drivers/leds/leds-lp3952.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-lp3952.c`
Purpose: TI LP3952 RGB array driver using regmap plus ACPI/device-property labels to register up to six mono LEDs. Important symbols are `lp3952_set_brightness()`, `lp3952_on_off()`, initialization through `lp3952_configure()`, and pattern-generator helpers like `lp3952_set_pattern_gen_cmd()`. Dependencies are I2C/regmap, `nrst` GPIO, device properties for labels (`blue2`, `green2`, etc.), and LED classdev registration. Integration role: programs the controller into active pattern-generator mode, then uses current-limit fields as brightness control; risks include odd brightness semantics (`1..4` mapped to Imax fractions), ACPI/property dependence for names, and no remove routine beyond devm cleanup.
