# Research: sources/bpf-next/drivers/pinctrl/pinctrl-loongson2.c

Source group: `group-003020-1b65ca7d3580`
Grouped report: `Docs/researches/groups/group-003020-1b65ca7d3580_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-loongson2.c`
- Purpose: simple Loongson 2 pinctrl/pinmux driver that toggles alternate functions through single register bits. Each muxable peripheral group maps to one enable bit in a shared register block.
- Important symbols/config: `struct loongson2_pmx_group`, `loongson2_pmx_groups[]`, `loongson2_pmx_functions[]`, `loongson2_pmx_set_mux()`, and the macros `PMX_GROUP`, `SPECIFIC_GROUP`, `FUNCTION`. Function 0 (`gpio`) clears the group bit; nonzero functions set it.
- Dependencies/integration: platform MMIO resource 0, generic `pinconf_generic_dt_node_to_map_all`, `pinctrl-utils` free-map helper, DT compatible `loongson,ls2k-pinctrl`, and `arch_initcall()` registration.
- Risks/study notes: visible static pin data looks inconsistent: `gpio_pins[]` contains gaps/duplicates (`43`, duplicate `46`) and does not line up cleanly with `loongson2_pctrl_pins[]`; the driver exposes no pinconf ops despite including pinconf headers, so its scope is effectively mux-only.
