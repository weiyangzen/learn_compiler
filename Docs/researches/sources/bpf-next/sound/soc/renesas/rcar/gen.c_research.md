# Research: sources/bpf-next/sound/soc/renesas/rcar/gen.c

Source group: `group-004380-aeb4cb305e74`
Grouped report: `Docs/researches/groups/group-004380-aeb4cb305e74_research.md`

## `sources/bpf-next/sound/soc/renesas/rcar/gen.c`
- Purpose: generation abstraction for register access; maps resource names (`ssi`, `ssiu`, `scu`, `adg`, `sdmc`) into regmaps and pseudo-register IDs shared by the rest of the driver.
- Important symbols/config: `struct rsnd_gen` stores per-base MMIO/regmap plus per-pseudo-register `regmap_field`; `rsnd_mod_read/write/bset()` are the central register accessors; `conf_common_*` tables define the ABI between pseudo-register enums in `rsnd.h` and real offsets/id strides; `rsnd_gen1_probe/gen2_probe/gen4_probe` choose mappings by SoC generation.
- Dependencies/integration/risks: every module depends on this file for register IO; debugfs also uses its physical/base-address helpers. Study note: this file is the best map for translating pseudo-register names to actual hardware windows. Risk is silent breakage when offset tables diverge from new silicon revisions; unsupported register accesses only log at runtime.
