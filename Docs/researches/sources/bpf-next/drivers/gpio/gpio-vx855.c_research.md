# Research: sources/bpf-next/drivers/gpio/gpio-vx855.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-vx855.c`
- Purpose: gpiolib driver for the VIA VX855 southbridge’s mixed GPI/GPO/GPIO I/O-port-backed pins.
- Important symbols/config: three line classes are flattened into one gpiochip: 14 input-only GPIs, 13 output-only GPOs, 15 open-drain GPIOs; helper bit-mapping functions translate logical offsets to hardware bit positions.
- Dependencies: platform resources providing two I/O regions (`io_gpi`, `io_gpo`), port I/O (`inl/outl`), spinlock for output register serialization.
- Integration role: probe gets I/O resources from a parent MFD/platform device, tolerates ACPI owning the regions, configures a single gpiochip with names and `set_config`.
- Risks/study notes: direction semantics are hardware-specific and asymmetric; open-drain GPIO “input” is implemented by driving the output bit high; `.base = 0` requests a fixed global base, unlike newer dynamic-base drivers.
