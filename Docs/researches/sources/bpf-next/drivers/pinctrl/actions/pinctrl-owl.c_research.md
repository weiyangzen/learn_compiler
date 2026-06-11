# Research: sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.c

Source group: `group-002992-6449563e0c7f`
Grouped report: `Docs/researches/groups/group-002992-6449563e0c7f_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/pinctrl-owl.c`
Purpose: common Actions OWL pinctrl/gpio/IRQ implementation shared by SoC-specific tables. It registers Linux `pinctrl`, `pinmux`, `pinconf`, and `gpio_chip` interfaces, then maps SoC metadata from `struct owl_pinctrl_soc_data` into register updates.

Important symbols/configuration: `struct owl_pinctrl` is the runtime state holder. `owl_update_bits()`, `owl_read_field()`, and `owl_write_field()` are the register-field helpers. `owl_pinctrl_ops`, `owl_pinmux_ops`, and `owl_pinconf_ops` expose generic pinctrl behavior. `owl_set_mux()` computes shared MFP field values via `get_group_mfp_mask_val()`. GPIO and IRQ support centers on `owl_gpio_get_port()`, the `owl_gpio_*` methods, `irq_set_type()`, `owl_gpio_irqchip`, `owl_gpio_irq_handler()`, and `owl_gpio_init()`. `owl_pinctrl_probe()` wires clocks, MMIO, pinctrl registration, IRQ discovery, and GPIO registration.

Dependencies: Linux pinctrl core, generic pinconf helpers, gpiochip/irqchip APIs, platform/OF resource APIs, and SoC callbacks `padctl_arg2val` / `padctl_val2arg`. All SoC-specific register layouts, pads, groups, functions, and ports come from the header-defined data structures.

Integration role: this file is the reusable engine for `pinctrl-s500.c`, `pinctrl-s700.c`, and `pinctrl-s900.c`. Those files only need to supply static descriptors and a probe wrapper.

Risks: many mux groups share the same register field, so correctness depends entirely on SoC tables matching hardware. `get_group_mfp_mask_val()` wraps function indices larger than field width (`id -= option_num`), which is subtle and table-sensitive. IRQ both-edge support is software-emulated by flipping edge polarity in `owl_gpio_irq_ack()`, so missed edges are possible under fast toggling. `owl_pinctrl_desc` is a writable global reused in probe, which is simple but not per-instance.

Study notes: read this file first to understand the contract that SoC tables must satisfy: groups expose either mux, drive-strength, or slew-rate fields; per-pad pinconf only supports pull/schmitt via table lookups; GPIO numbering is flattened across ports and then remapped back by `owl_gpio_get_port()`.
