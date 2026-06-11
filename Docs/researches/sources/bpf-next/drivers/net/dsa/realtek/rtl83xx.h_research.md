# Research: sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.h

Source group: `group-002375-a3080e43505c`
Grouped report: `Docs/researches/groups/group-002375-a3080e43505c_research.md`

## `sources/bpf-next/drivers/net/dsa/realtek/rtl83xx.h`
- Purpose: small public header for the shared RTL83xx Realtek support layer.
- Important symbols/configuration: `struct realtek_interface_info` defines low-level `reg_read`/`reg_write` callbacks; declares exported helpers for locking, MDIO setup, probe/register/shutdown/remove, and reset assert/deassert.
- Dependencies: consumers are Realtek front-end drivers and per-chip subdrivers; the API assumes `struct realtek_priv`, `struct dsa_switch`, and `struct device` from included kernel headers elsewhere.
- Integration role: formalizes the boundary between transport drivers (`realtek_smi`, `realtek_mdio`), common core (`rtl83xx.c`), and chip-specific implementations.
- Risks: minimal type information here means most semantics are contractual, not enforced; callers must already understand regmap locking and lifecycle ordering from the `.c` implementation.
- Study notes: best read after `rtl83xx.c`; by itself it is only an interface surface.
