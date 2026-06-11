# Research: sources/bpf-next/drivers/scsi/qedi/Makefile

Source group: `group-003255-df3d8acbd7a8`
Grouped report: `Docs/researches/groups/group-003255-df3d8acbd7a8_research.md`

## `sources/bpf-next/drivers/scsi/qedi/Makefile`
Purpose: object composition for the QEDI module.

Important symbols/configuration:
- Main aggregate object: `qedi.o`.
- Always-built objects: `qedi_main.o qedi_iscsi.o qedi_fw.o qedi_sysfs.o qedi_dbg.o qedi_fw_api.o`.
- Conditional debugfs support: `qedi_debugfs.o` under `CONFIG_DEBUG_FS`.

Dependencies:
- Mirrors the code split between core lifecycle, iSCSI transport, firmware formatting, sysfs, and debug support.

Integration role:
- Shows `qedi_fw.c` and `qedi_fw_api.c` are separate: one handles live request/completion logic, the other builds firmware task contexts/WQEs.

Risks:
- None in logic, but debugfs code is compiled out entirely without `CONFIG_DEBUG_FS`, affecting recovery/debug behavior visibility.

Study notes:
- Useful roadmap for navigating the driver by responsibility.
