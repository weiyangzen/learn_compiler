# Research: sources/bpf-next/sound/soc/codecs/adav80x.h

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adav80x.h`
Purpose: public definitions for the ADAV80x core and wrappers.

Important symbols/configuration: exports `adav80x_regmap_config` and `adav80x_bus_probe()`, plus PLL source IDs, PLL IDs, and clock-source/sysclk-output enums.

Dependencies/integration: used by both bus wrappers and the core.

Risks: note enum value reuse: `ADAV80X_CLK_XTAL` and `ADAV80X_CLK_SYSCLK1` both equal `6`, relying on direction/context in `set_sysclk()`.

Study notes: the overlapping enum values are intentional but worth remembering during call-site review.
