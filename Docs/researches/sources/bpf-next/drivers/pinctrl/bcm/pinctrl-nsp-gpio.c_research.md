# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-nsp-gpio.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-nsp-gpio.c`
Purpose: Broadcom Northstar Plus chipCommonA GPIO controller with integrated pinconf for GPIO-mode pins and optional IRQ support. Important symbols: `struct nsp_gpio` owns MMIO bases, `gpio_chip`, local pinctrl device, and raw spinlock; `nsp_set_bit()`/`nsp_get_bit()` abstract register-bit access across GPIO block vs I/O-control block; `nsp_gpio_irq_handler()` merges edge and level sources; `nsp_gpio_register_pinconf()` creates a one-group local pinctrl view for generic pinconf. Dependencies/integration: platform resources 0/1, DT `ngpios`, optional parent IRQ, gpiochip IRQ helpers, and coordination with the separate NSP mux driver to route pins to GPIO first. Risks: `nsp_pin_config_group_{get,set}()` are stubs returning 0, so group-level pinconf is effectively unimplemented; `nsp_gpio_set_slew()` lacks explicit locking unlike other pinconf setters; pinconf only supports pull/drive/slew, not richer generic options. Study notes: drive strength is encoded bit-sliced across multiple `NSP_GPIO_DRV_CTRL` registers, which is the main nontrivial hardware mapping here.
