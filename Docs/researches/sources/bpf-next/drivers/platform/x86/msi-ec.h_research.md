# Research: sources/bpf-next/drivers/platform/x86/msi-ec.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/msi-ec.h`
- Purpose: Defines the MSI EC configuration schema.
- Important symbols: firmware metadata addresses, sentinel addresses, sub-config structs for charge control, webcam, fn/win swap, cooler boost, shift mode, super battery, fan mode, temperature/fan telemetry, LEDs, keyboard backlight, and the top-level `struct msi_ec_conf`.
- Dependencies/integration: Consumed by `msi-ec.c`; likely intended to support additional feature code elsewhere, though not visible in this subset.
- Risks: Comments reveal uncertainty in several fields; the schema permits unsupported/unknown addresses, so consumers must validate before use.
- Study notes: The fixed-size `modes[5]` arrays simplify hardcoding but imply a small static feature space.
