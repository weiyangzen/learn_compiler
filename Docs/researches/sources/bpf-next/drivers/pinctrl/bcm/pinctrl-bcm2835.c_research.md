# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm2835.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm2835.c`
- **Purpose:** Combined pinctrl/GPIO/IRQ driver for Broadcom BCM2835 and BCM2711 GPIO blocks, with DT parsing for legacy `brcm,*` bindings and generic pinconf bindings.
- **Important symbols/config:** `struct bcm2835_pinctrl`; register layout macros (`GPFSEL0`, `GPSET0`, `GPEDS0`, `GPPUD`, `GP_GPIO_PUP_PDN_CNTRL_REG0`); SoC split via `bcm_plat_data`; module param `persist_gpio_outputs`; legacy/custom pinconf param `BCM2835_PINCONF_PARAM_PULL`.
- **Dependencies/integration:** Uses gpiolib, pinctrl core, irqdomain/chained IRQ handling, OF matching (`brcm,bcm2835-gpio`, `brcm,bcm2711-gpio`, `brcm,bcm7211-gpio`), and DT map conversion for mux/pull settings. BCM2711 swaps in different `gpio_chip`, `pinctrl_desc`, and `pinconf_ops`.
- **Behavior notes:** `bcm2835_pinctrl_fsel_set()` serializes FSEL writes and forces non-GPIO transitions through `GPIO_IN`; IRQ support tracks per-bank enable maps and programs edge/level detection registers directly; BCM2835 and BCM2711 differ mainly in pull-control hardware (`GPPUD`/`GPPUDCLK` versus `GP_GPIO_PUP_PDN_CNTRL_REG0`).
- **Risks:** `bcm2835_pctl_get_groups_count()` and `bcm2835_pmx_get_function_groups()` hardcode `BCM2835_NUM_GPIOS` (54), so BCM2711’s extra GPIOs 54-57 are visibly under-enumerated despite 58-pin descriptors. Wake-IRQ parsing for BCM7211 depends on a fixed interrupt ordering.
- **Study notes:** This file is the reference model for Broadcom “full service” drivers in this subset: direct MMIO helpers, explicit GPIO chip wiring, explicit irqchip wiring, and custom DT translation.
