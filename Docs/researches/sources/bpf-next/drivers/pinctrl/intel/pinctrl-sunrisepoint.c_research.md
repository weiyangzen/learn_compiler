# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-sunrisepoint.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-sunrisepoint.c`
- Purpose: data-driven Intel Sunrisepoint PCH pinctrl/GPIO description for LP and H variants, then ACPI registration through `intel_pinctrl_probe_by_hid`.
- Important symbols: register-layout macros (`SPT_*_PAD_OWN`, `PADCFGLOCK`, `HOSTSW_OWN`, `GPI_IS`, `GPI_IE`), pin tables (`sptlp_pins`, `spth_pins`), mux groups/functions, community tables, and `intel_pinctrl_soc_data`.
- Dependencies/integration: relies on `pinctrl-intel.h` macros such as `INTEL_COMMUNITY_*`, `PIN_GROUP`, `FUNCTION`; ACPI HIDs `INT344B`, `INT3451`, `INT345D`; init via `subsys_initcall`.
- Risks/study notes: visible table anomalies look copy-paste-prone: `sptlp_uart2_pins`/`spth_uart2_pins` duplicate pin `71` and omit `70`; `sptlp_spi1_groups`/`spth_spi1_groups` point to `"spi0_grp"` instead of `"spi1_grp"`. LP uses compact community macros, while H uses explicit `intel_padgroup` arrays.
