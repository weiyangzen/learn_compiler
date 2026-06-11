# Research: sources/bpf-next/include/linux/power/max77705_charger.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/max77705_charger.h`
Internal register/bitfield description for the Maxim MAX77705 charger, plus predeclared `reg_field` mappings and a driver data struct. Important content is the large set of `MAX77705_*` bit definitions, `enum max77705_field_idx`, `max77705_reg_field[]`, and `struct max77705_charger_data`. It depends on regmap/regmap-field and power-supply battery info; integration is direct with a regmap-based charger driver. Risks are high because the static `reg_field` table is effectively hardware ABI, and mistaken shifts/masks or current-step assumptions would misprogram charging limits or modes.
