# Research: sources/bpf-next/include/uapi/linux/major.h

Source group: `group-003874-31d26fbf6517`
Grouped report: `Docs/researches/groups/group-003874-31d26fbf6517_research.md`

## `sources/bpf-next/include/uapi/linux/major.h`
- Purpose: registry of classic major device numbers for block/char devices.
- Important symbols: the many `*_MAJOR` constants such as `MEM_MAJOR`, `TTY_MAJOR`, `LP_MAJOR`, `LOOP_MAJOR`, `MISC_MAJOR`, `USB_CHAR_MAJOR`, `BLOCK_EXT_MAJOR`.
- Dependencies/configuration: standalone constants with a doc pointer to `Documentation/admin-guide/devices.rst`.
- Integration role: enables userspace and low-level tooling to interpret or construct `dev_t`-related policy/configuration using stable major numbers.
- Risks: many values are historical and architecture/subsystem specific; modern dynamic device management often makes direct use less central.
- Study notes: best treated as a compatibility table, not as discovery logic.
