# Research: sources/bpf-next/drivers/mfd/si476x-prop.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/si476x-prop.c`
**Purpose:** exposes SI476x chip properties through a custom `regmap` facade. **Key symbols:** revision-specific validators `si476x_core_is_valid_property_a10/a20/a30()`, readonly filter `si476x_core_is_readonly_property()`, custom regmap ops calling `si476x_core_cmd_get_property()` / `...set_property()`, exported `devm_regmap_init_si476x()`. **Dependencies/integration:** depends on `struct si476x_core`, chip revision enums, and the command helpers from `si476x-core.h`; subdrivers can use the returned regmap instead of speaking command protocol directly. **Risks/study notes:** property allowlists are hard-coded and revision-layered, so new silicon or spec drift requires table maintenance; `BUG_ON()` makes bad revision state fatal; `max_register` is broad but actual accessibility is enforced dynamically.
