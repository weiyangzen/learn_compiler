# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.c

Source group: `group-002248-060a57e63bdd`
Grouped report: `Docs/researches/groups/group-002248-060a57e63bdd_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/mxl111sf-gpio.c`
- Purpose: GPIO and pin-mux control for MxL111SF, including both native GPIO registers and external PCA9534 port-expander handling.
- Important symbols: `mxl111sf_set_gpo_state()`, `mxl111sf_get_gpi_state()`, `mxl111sf_config_gpio_pins()`, `mxl111sf_config_pin_mux_modes()`, `mxl111sf_gpio_mode_switch()`.
- Dependencies: uses raw register access helpers plus Linux I2C transfers on the device adapter; mode constants come from `mxl111sf-gpio.h`.
- Integration role: used during frontend bring-up in `mxl111sf.c` to switch between DVB-T, ATSC, and Mobile-H wiring modes and to configure TS/SPI/I2S pin roles.
- Risks: PCA9534 helpers ignore `state->port_expander_addr` and always talk to fixed `0x40>>1`; several `i2c_transfer()` calls ignore return values; mode-switch sequencing is timing-sensitive and implemented with hardcoded sleeps.
- Study notes: this file is where board-level routing lives; the chip can repurpose many pins between MPEG TS, SPI, BT656/I2S, and GPIO.
