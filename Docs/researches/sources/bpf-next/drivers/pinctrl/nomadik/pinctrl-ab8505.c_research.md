# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8505.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8505.c`
- Purpose: AB8505-specific companion data for the ABx500 core, analogous to `pinctrl-ab8500.c` but for a much smaller exposed pin set.
- Important symbols: `ab8505_pins[]`, `ab8505_pinranges[]`, group/function arrays, `ab8505_alternate_functions[]`, IRQ cluster table, and `abx500_pinctrl_ab8505_init()`.
- Dependencies/config: same layering as AB8500, using AB8500/AB9540 interrupt IDs and ABx500 helper macros.
- Integration role: supplies one `abx500_pinctrl_soc_data` instance used by the common ABx500 probe path.
- Risks: `ab8505_functions[]` contains `FUNCTION(extvibra)` twice, which is likely an accidental duplicate function entry; as with AB8500, the alternate-function encoding is table-heavy and sparse GPIO numbering makes edits error-prone.
- Study notes: compare this file with AB8500 to see how the same common core scales down to a mostly sparse GPIO namespace with fewer mux options.
