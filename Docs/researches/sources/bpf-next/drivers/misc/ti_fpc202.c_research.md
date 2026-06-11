# Research: sources/bpf-next/drivers/misc/ti_fpc202.c

Source group: `group-002311-34176466022f`
Grouped report: `Docs/researches/groups/group-002311-34176466022f_research.md`

## `sources/bpf-next/drivers/misc/ti_fpc202.c`
- Purpose: I2C driver for TI FPC202 dual-port controller, combining GPIO exposure, LED control, and downstream I2C address translation via `i2c-atr`.
- Important symbols: `struct fpc202_priv`; GPIO/register layout macros; LED mode/PWM/blink helpers; address translation registers `FPC202_REG_MOD_DEV` / `FPC202_REG_AUX_DEV`; ATR callbacks `fpc202_attach_addr()` / `fpc202_detach_addr()`.
- Core flow: `fpc202_probe()` allocates state, enables the chip, registers a gpiochip, creates an `i2c_atr`, optionally registers LEDs from child DT nodes, then probes per-port child nodes to add ATR adapters and initialize translation slots to an invalid address.
- Dependencies: SMBus byte ops, gpiochip API, LED classdev API, `i2c-atr`, OF child-node parsing, optional enable GPIO.
- Integration role: one hardware block is surfaced three ways: GPIO lines, LED class devices for LED-capable outputs, and two translated downstream I2C buses with fixed alias assignment based on controller address and port number.
- Risks: `fpc202_gpio_direction_output()` ignores the return value of `fpc202_gpio_set()`. LED/GPIO ownership is deliberately exclusive via `gpiochip_request_own_desc()`, so DT conflicts matter. The AUX register programming is based on empirical behavior, not clearly documented hardware semantics.
- Study notes: the offset-based register math is central. First understand GPIO numbering, then the LED register formulas, then the alias model where each port owns two aliases and alias parity maps to device slot 0/1.
