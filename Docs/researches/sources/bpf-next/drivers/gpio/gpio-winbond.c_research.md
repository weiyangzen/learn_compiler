# Research: sources/bpf-next/drivers/gpio/gpio-winbond.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-winbond.c`
- Purpose: ISA/Super-I/O GPIO driver for Winbond/Nuvoton W83627UHG-family chips, configured almost entirely by module parameters.
- Important symbols/config: `struct winbond_gpio_params` controls SIO base, enabled ports, output mode, and whether firmware-owned multifunction pins may be overridden; `winbond_gpio_infos[]` describes each of the six GPIO ports plus conflict metadata.
- Dependencies: Super-I/O config space entry/exit sequence on I/O ports 0x2e/0x4e, ISA driver hooks, module parameters, gpiolib.
- Integration role: `match` probes candidate SIO bases and validates chip ID, `probe` enters config mode, enables/configures selected GPIO ports, then registers one gpiochip spanning only enabled ports.
- Risks/study notes: behavior depends heavily on module parameters and on multiplexed firmware-controlled functions; some conflicts only warn while others force-disable ports; port 2 pins tied to LED/beep/I2C are intentionally blocked unless explicitly allowed.
