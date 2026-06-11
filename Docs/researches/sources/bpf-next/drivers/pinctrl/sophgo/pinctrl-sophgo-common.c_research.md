# Research: sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo-common.c

Source group: `group-003058-a1fcb5694e2f`
Grouped report: `Docs/researches/groups/group-003058-a1fcb5694e2f_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/pinctrl-sophgo-common.c`
- Purpose: generic Sophgo pinctrl glue layer shared by CV18xx and SG2042-family drivers.
- Important symbols: `sophgo_get_pin`, `sophgo_pctrl_dt_node_to_map`, `sophgo_pmx_set_mux`, `sophgo_pconf_set`, `sophgo_pconf_group_set`, `sophgo_pinctrl_probe`, plus conversion helpers for pull/OC/Schmitt maps.
- Dependencies: expects SoC-specific `sophgo_cfg_ops`, `sophgo_vddio_cfg_ops`, and a sorted `pindata` array usable by `bsearch()`.
- Integration role: handles DT parsing of child groups under a function node, dynamic creation of generic pinctrl groups/functions, common locking, and generic translation from physical values to register indices.
- DT behavior: per child node it reads `pinmux` cells, resolves pins with `sophgo_get_pin()`, runs SoC validators, optionally parses generic pinconf, then registers a mux group and optional configs group.
- Risks: `sophgo_pconf_group_set()` ignores return values from `sophgo_pin_set_config()` inside the loop, so later write failures would be dropped; `sophgo_pconf_set()` converts any compute failure into `-ENOTSUPP`, losing finer error detail.
- More risks: `bsearch()` only works if `pindata` is sorted by `pin.id`; that invariant is not checked here.
- Study notes: conversion helpers are deliberately generic: drive-strength uses first map entry `>= target`, Schmitt requires exact match, and typical pull values are delegated entirely to SoC tables.
