# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-wpcm450.c

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-wpcm450.c`
Purpose: pinctrl/GPIO driver for the older WPCM450 BMC. Unlike the NPCM drivers, GPIO event/interrupt registers are centralized, while GPIO data/config registers are bank-specific.

Important symbols/configuration: `struct wpcm450_bank` is the core hardware description: pin ranges, register offsets, and IRQ-bit mapping per bank. `struct wpcm450_pinctrl` adds a raw spinlock and `both_edges` bitmap for dual-edge emulation. `struct wpcm450_pincfg` plus `INV` encodes up to two mux choices per pin, including inverted MFSEL semantics for some selections.

Dependencies: pinctrl, gpio-generic, chained IRQ handling, syscon lookup of `"nuvoton,wpcm450-gcr"`, and a platform MMIO resource for the shared GPIO block. The file includes `../core.h` and uses firmware child nodes for bank registration.

Integration role: `wpcm450_setfunc()` updates GCR mux bits per group. `wpcm450_gpio_register()` instantiates each bank from `wpcm450_banks[]`, including input-only banks via `GPIO_GENERIC_NO_OUTPUT`. IRQ handling goes through centralized `GPEV*` registers; `wpcm450_gpio_fix_evpol()` emulates `IRQ_TYPE_EDGE_BOTH` by flipping polarity after each observed edge. Pinconf support is minimal: only debounce on GPIOs 0-15.

Risks: `wpcm450_irq_bitnum_to_gpio()` uses `>` instead of `>=` for the upper bound, which looks like a one-off acceptance bug. Dual-edge emulation is inherently race-sensitive and depends on repeated read/flip/read loops under tight locking. Several mux groups are empty or placeholder-like, e.g. `mben_pins[] = {}` and many `none`/`DVO` entries.

Study notes: this driver is much more bank-metadata-centric than the NPCM ones. IRQ capability is limited to a subset of GPIOs, so `wpcm450_banks[]` is the first table to inspect when debugging interrupts.
