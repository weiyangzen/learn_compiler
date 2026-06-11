# Research: sources/bpf-next/drivers/thermal/k3_bandgap.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/k3_bandgap.c`
TI K3 bandgap driver for AM654-class VTM hardware, reading raw ADC codes, applying a fixed lookup table, and registering one OF thermal zone per sensor. Core symbols are `k3_adc_to_temp[]`, `vtm_get_best_value()` for the errata workaround, `k3_bgp_read_temp()`, and runtime-PM-managed probe/remove; risks are hard dependence on the fixed ADC range/table and the assumption that averaging the two closest of three reads is sufficient to hide the hardware erratum.
