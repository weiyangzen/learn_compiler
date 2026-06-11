# Research: sources/bpf-next/drivers/nubus/nubus.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/nubus/nubus.c`
- **Purpose:** Core NuBus ROM parsing and bus enumeration logic for classic Macintosh systems. It scans slots, decodes bytelane-mapped ROM structures, builds board/resource objects, and optionally populates procfs metadata.
- **Important symbols/config:** `nubus_populate_procfs` controls deep procfs population. Low-level ROM walkers `nubus_get_rom()`, `nubus_move()`, `nubus_readdir()`, and helpers like `nubus_dirptr()` are fundamental. Global `nubus_func_rsrcs` stores discovered functional resources. `nubus_add_board()` performs per-slot parsing and registration.
- **Dependencies:** Uses arch-specific Macintosh environment (`MACH_IS_MAC`, `hwreg_present`, `nubus_slot_addr`), Linux device core, proc helpers declared in NuBus headers, and board/resource structs from `linux/nubus.h`.
- **Integration role:** Boot-time subsystem initializer. `nubus_init()` registers a parent device, scans slots 9..14, parses format blocks / resource directories, creates `nubus_board` devices, and records subordinate functional resources for drivers and procfs.
- **Risks:** Parsing trusts hardware ROM structure formats, signed 24-bit offsets, and bytelane maps; malformed ROMs can produce odd offsets and many warning paths exist. Resource discovery is deliberately permissive: unknown resources may still be exported to procfs, and duplicate/non-ascending resource IDs are only lightly sanitized.
- **Study notes:** Read in layers: bytelane/ROM primitives, generic directory walking, then board/functional-resource decoders. `nubus_add_board()` is the best top-level entry point for understanding enumeration.
