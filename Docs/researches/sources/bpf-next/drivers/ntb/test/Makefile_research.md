# Research: sources/bpf-next/drivers/ntb/test/Makefile

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/Makefile`
- **Purpose:** Kbuild mapping from NTB test Kconfig symbols to object files.
- **Important symbols/config:** `obj-$(CONFIG_NTB_PINGPONG)`, `CONFIG_NTB_TOOL`, `CONFIG_NTB_PERF`, `CONFIG_NTB_MSI_TEST`.
- **Dependencies:** Directly depends on the Kconfig symbols from the same directory.
- **Integration role:** Controls whether the test clients build as built-ins or modules.
- **Risks:** None beyond standard config/build selection.
- **Study notes:** Confirms there are four independently buildable test clients and no extra composite objects.
