# Research: sources/bpf-next/arch/arm/mach-s3c/setup-i2c1-s3c64xx.c

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/setup-i2c1-s3c64xx.c`
- Purpose: GPIO mux helper for I2C bus 1, mapping `GPB(2..3)` to SFN6 with pull-ups.
- Dependencies/integration: same role as I2C0 helper but for the second controller. Risk: alternate function number differs from bus 0.
