# Research: sources/bpf-next/drivers/gpio/gpio-raspberrypi-exp.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-raspberrypi-exp.c`
Firmware-mediated GPIO expander driver for Raspberry Pi, where all operations go through mailbox property calls to the VPU firmware and map onto GPIOs 128-135. The message structs (`gpio_set_config`, `gpio_get_config`, `gpio_get_set_state`) are the whole ABI here, and direction changes preserve firmware-managed polarity by first calling `rpi_exp_gpio_get_polarity()`. Integration is platform/OF under the firmware node with `devm_rpi_firmware_get()`, and the study note is that there is no local state or IRQ support: every get/set/direction request is a firmware round-trip.
