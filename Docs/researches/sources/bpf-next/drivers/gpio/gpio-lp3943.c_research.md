# Research: sources/bpf-next/drivers/gpio/gpio-lp3943.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-lp3943.c`
- Purpose: GPIO driver for LP3943 LED/GPIO expander, reusing pin-mux registers to emulate GPIO direction and value operations.
- Important symbols/configuration: 16 GPIOs; `input_mask` tracks software-known direction because hardware lacks a separate direction register; `lp3943_gpio_set_mode()` writes mux fields from `lp3943->mux_cfg`; input status comes from `GPIO_A/B` registers while output state is inferred from mux mode encodings.
- Dependencies/integration: platform child under LP3943 MFD; uses parent `struct lp3943` accessors and mux table.
- Risks/study notes: `get()` correctness depends on `input_mask` staying coherent with all direction changes; output readback fails with `-EINVAL` if mux register contains a non-GPIO output mode; request/free serialize ownership via `lp3943->pin_used`.
