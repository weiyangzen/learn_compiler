# Research: sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.c

Source group: `group-002599-37462a21dcdc`
Grouped report: `Docs/researches/groups/group-002599-37462a21dcdc_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_police.c`
- Purpose: translates generic policer configuration into ANA policer register programming and validates TC police actions for hardware offloadability.
- Important symbols/config: mode constants (`POL_MODE_*`), policer index layout (`POL_IX_PORT`, `POL_IX_QUEUE`), fixed `POL_ORDER`, and `qos_policer_conf_set()` conversion rules for kbps/fps and burst units.
- Dependencies/integration: uses ANA policer registers/macros from SoC headers; `ocelot_flower.c` and `ocelot_net.c` call `ocelot_policer_validate()` and per-port policer add/del wrappers.
- Behavior: conversion handles line/data/frame rate modes, optional dual leaky bucket CIR/PIR coupling, discard-on-zero cases, and register limit checks before programming mode/PIR/CIR/state registers.
- Risks/study notes: supported offload is intentionally narrow: exceed must drop, conform must pipe/accept, no peakrate/avrate/overhead/pps; burst limits are hard-clamped to hardware-specific maxima, so user-visible units do not map linearly at extremes.
