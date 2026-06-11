# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.h

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-gpio.h`
- Purpose: exports GPIO initialization/registration and defines logical reset request IDs.
- Important symbols: `enum cx18_gpio_reset_type` values (`I2C`, `Z8F0811`, `XC2028`) form the reset control ABI used by the rest of the driver.
- Integration role: used by probe, I2C init, tuner reset callbacks, and ioctl default handling.
