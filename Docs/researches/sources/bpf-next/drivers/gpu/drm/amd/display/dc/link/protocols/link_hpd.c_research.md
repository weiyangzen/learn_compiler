# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_hpd.c`
- Purpose: basic HPD management: query state, enable/disable HPD, configure HPD filters, and resolve GPIO/IRQ-backed HPD line identifiers.
- Key symbols: `link_get_hpd_state()`, `link_enable_hpd()`, `link_disable_hpd()`, `link_enable_hpd_filter()`, `program_hpd_filter()`, `link_get_hpd_gpio()`, `get_hpd_line()`.
- Dependencies: mainly `link_enc` virtual methods and BIOS/GPIO services (`get_hpd_info`, `get_gpio_pin_info`, `dal_gpio_service_create_irq`).
- Integration/risk/study notes: filter timing differs by signal type; DP gets short connect delay, HDMI/DVI much longer. `get_hpd_line()` conditionally uses GPIO path only up to `DCN_VERSION_4_01`, hinting newer hardware prefers encoder-based routing.
