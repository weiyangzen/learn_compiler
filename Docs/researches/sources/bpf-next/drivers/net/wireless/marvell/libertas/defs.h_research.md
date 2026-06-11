# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/defs.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/defs.h`
- Purpose: global constants, debug infrastructure, limits, enums, and firmware/feature bit definitions for Libertas.
- Important symbols: debug bitmask groups and macros, buffer sizes (`LBS_CMD_BUFFER_SIZE`, `LBS_UPLD_SIZE`), firmware capability bits, region/channel constants, power-save enums, command/download state enums.
- Dependencies: compile-time `CONFIG_LIBERTAS_DEBUG` toggles `DEBUG`/`PROC_DEBUG`.
- Integration role: foundational contract header included by most of Libertas.
- Risks: many magic constants are firmware ABI. Debug macros use raw `printk`; `lbs_deb_hex` only exists under `DEBUG`, so call sites depend on macro behavior.
- Study notes: several limits are protocol-derived rather than generic kernel choices, e.g. number of command buffers, channel counts, WOL masks.
