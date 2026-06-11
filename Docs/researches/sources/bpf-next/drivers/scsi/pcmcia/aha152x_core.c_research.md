# Research: sources/bpf-next/drivers/scsi/pcmcia/aha152x_core.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/aha152x_core.c`
- **Purpose:** Build wrapper that compiles the generic `aha152x.c` core in PCMCIA mode.
- **Important symbols/config:** Defines `AHA152X_PCMCIA` and `AHA152X_STAT` before including `aha152x.c`.
- **Dependencies/integration:** No standalone logic; it reuses the shared Adaptec core with compile-time feature switches.
- **Risks:** Behavior is largely hidden in the included file, so this unit’s ABI/logic changes track `aha152x.c` rather than local code.
- **Study notes:** Treat this as a configuration shim, not a driver implementation.
