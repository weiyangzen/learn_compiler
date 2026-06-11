# Research: sources/bpf-next/arch/mips/lantiq/xway/prom.c

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/xway/prom.c`
Purpose: XWAY-family SoC identification.

Important symbols/configuration: `ltq_soc_detect()` reads `LTQ_MPS_CHIPID`, maps part IDs to names/types/compatible strings across Danube/Twinpass/Amazon_SE/AR9/VR9/AR10/GRX390 families, and formats revision as `"1.%d"`.

Dependencies/integration: called by common `prom_init()`; depends on many SoC ID constants from `lantiq_soc.h`.

Risks: unknown IDs are `unreachable()`; Amazon_SE explicitly panics if built with PCI enabled.

Study notes: this is the source of `of_machine_is_compatible()` expectations used later in XWAY sysctrl code.
