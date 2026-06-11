# Research: sources/bpf-next/drivers/gpio/gpio-viperboard.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-viperboard.c`
- Purpose: USB-backed GPIO driver for Nano River Viperboard, exposing two 16-line gpiochips (`gpioa`, `gpiob`) via a platform child of the Viperboard MFD.
- Important symbols/config: `vprbrd_gpioa_msg` and `vprbrd_gpiob_msg` are the on-wire control messages; `gpioa_freq` module param maps to `gpioa_clk` in `vprbrd_gpio_init()`. GPIO A uses per-pin command messages; GPIO B uses bitmask/value updates.
- Dependencies: gpiolib, USB control transfers, `struct vprbrd` from `<linux/mfd/viperboard.h>`, shared transfer buffer `vb->buf`, and `vb->lock`.
- Integration role: `vprbrd_gpio_probe()` registers two gpiochips; runtime ops translate gpiolib direction/get/set into `usb_control_msg()` transactions using Viperboard-specific request codes.
- Risks/study notes: output state is shadowed in software (`gpioa_val`, `gpiob_val`) and returned for output pins instead of rereading hardware; many failures collapse to `-EREMOTEIO`; GPIO A direction/set path duplicates message assembly; GPIOb get returns raw `ret` on short read instead of normalizing to `-EREMOTEIO`.
