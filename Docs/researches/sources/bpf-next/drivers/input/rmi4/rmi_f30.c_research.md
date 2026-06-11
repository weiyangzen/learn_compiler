# Research: sources/bpf-next/drivers/input/rmi4/rmi_f30.c

Source group: `group-002029-e509d31bc4cf`
Grouped report: `Docs/researches/groups/group-002029-e509d31bc4cf_research.md`

## `sources/bpf-next/drivers/input/rmi4/rmi_f30.c`
- Purpose: RMI Function 30 GPIO/LED/haptic/mechanical-button handler, mainly used here for GPIO-backed button reporting.
- Important symbols: `struct f30_data` keeps feature bits, control-block metadata, GPIO-to-key map, and optional link to F03; `rmi_f30_initialize()` parses queries and builds a control-register layout; `rmi_f30_map_gpios()` chooses input buttons; `rmi_f30_attention()` reports button state from GPIO data.
- Dependencies: RMI query/control/data access, shared input device, platform `gpio_data` policy, optional F03 linkage for trackstick button overrides.
- Integration role: maps GPIO-backed buttons on Synaptics devices into Linux key events or into PS/2 pass-through extra buttons when trackstick mode is enabled.
- Risks: `ctrl_regs_size` uses GNU `?:` shorthand (`a ?: b`), meaning zero-sized layouts fall back to the maximum buffer size; only buttons up to `TRACKSTICK_RANGE_END` are considered for mapping; behavior depends heavily on control register semantics established elsewhere.
- Study notes: the file is effectively a register-layout constructor plus button mapper. Trackstick integration mirrors the same pattern as F3A.
