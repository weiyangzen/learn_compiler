# Research: sources/bpf-next/drivers/soc/ti/pruss.h

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/pruss.h`
- Purpose: internal PRUSS CFG register definitions and two small inline helpers for regmap-backed CFG read/update.
- Important symbols: register offsets like `PRUSS_CFG_GPCFG(x)`, masks for GPI/mux/MII/XFR control, `pruss_cfg_read()`, `pruss_cfg_update()`.
- Dependencies/integration: used by `pruss.c` exported APIs and any internal code that manipulates PRUSS CFG state through `struct pruss`.
- Risks: no extra serialization here beyond whatever callers impose; correctness depends on the caller passing a valid `struct pruss`.
- Study notes: it documents the minimal programmable PRUSS CFG surface that the subsystem intentionally exposes.
