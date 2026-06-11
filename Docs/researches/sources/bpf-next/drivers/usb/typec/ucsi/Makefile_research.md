# Research: sources/bpf-next/drivers/usb/typec/ucsi/Makefile

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/Makefile`
- **Purpose:** Build composition for the UCSI core and backend modules.
- **Important symbols/configuration:** `typec_ucsi-y := ucsi.o`, optional aggregation of `debugfs.o`, `trace.o`, `psy.o`, `displayport.o`, and `thunderbolt.o` depending on config flags, plus separate backend objects like `ucsi_acpi.o` and `ucsi_ccg.o`.
- **Dependencies:** `CONFIG_DEBUG_FS`, `CONFIG_TRACING`, `CONFIG_POWER_SUPPLY`, `CONFIG_TYPEC_DP_ALTMODE`, `CONFIG_TYPEC_TBT_ALTMODE`, and backend config symbols from Kconfig.
- **Integration role:** Shows that `ucsi.o` is the core and the altmode/power/debug pieces are compiled directly into `typec_ucsi.o`, while transport layers are standalone modules.
- **Risks:** `CFLAGS_trace.o := -I$(src)` is a local build quirk needed for trace header inclusion; trace build failures often come from missing include-path setup like this.
- **Study notes:** This file is the quickest way to see which code paths vanish entirely under config stubs in `ucsi.h`.
