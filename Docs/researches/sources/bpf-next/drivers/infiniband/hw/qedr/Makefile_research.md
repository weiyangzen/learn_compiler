# Research: sources/bpf-next/drivers/infiniband/hw/qedr/Makefile

Source group: `group-002005-8264556680fa`
Grouped report: `Docs/researches/groups/group-002005-8264556680fa_research.md`

## `sources/bpf-next/drivers/infiniband/hw/qedr/Makefile`
- **Purpose:** Declares the translation units that form the `qedr` module.
- **Important symbols/configuration:** `qedr-y := main.o verbs.o qedr_roce_cm.o qedr_iw_cm.o`; module target is `qedr.o` when `CONFIG_INFINIBAND_QEDR` is enabled.
- **Dependencies / integration / risks / study notes:** Confirms the driver is split into common registration (`main.c`), verbs logic (`verbs.o`, not shown here), and separate RoCE/iWARP CM paths.
