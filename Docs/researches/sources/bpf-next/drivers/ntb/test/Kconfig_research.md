# Research: sources/bpf-next/drivers/ntb/test/Kconfig

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/Kconfig`
- **Purpose:** Declares selectable NTB test/debug clients: ping-pong, debug tool, raw performance test, and MSI test.
- **Important symbols/config:** `NTB_MSI_TEST` depends on `NTB_MSI`; the others are independent tristates. Help text makes these explicit as validation / debugging tools rather than production drivers.
- **Dependencies:** Consumed by Kbuild and tied to object selection in the sibling `Makefile`.
- **Integration role:** Enables optional client modules that exercise different slices of the NTB API surface.
- **Risks:** None in code logic here; main practical constraint is that enabling tests can expose unsafe or low-level interfaces through debugfs.
- **Study notes:** Use this file to understand intended user-facing roles of each `drivers/ntb/test/*` module.
