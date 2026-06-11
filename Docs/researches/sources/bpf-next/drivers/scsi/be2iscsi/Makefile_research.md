# Research: sources/bpf-next/drivers/scsi/be2iscsi/Makefile

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/Makefile`
Purpose: build manifest for the `be2iscsi` driver.

Important symbols/configuration:
- `obj-$(CONFIG_BE2ISCSI) += be2iscsi.o`
- Composite object members: `be_iscsi.o be_main.o be_mgmt.o be_cmds.o`

Dependencies:
- Directly tied to `CONFIG_BE2ISCSI`.

Integration role:
- Shows the driver is split into transport/session logic (`be_iscsi`), core/HBA logic (`be_main`), management helpers (`be_mgmt`), and mailbox/firmware command logic (`be_cmds`).

Risks:
- None in logic, but it exposes the true compilation unit boundaries.

Study notes:
- Useful as a map: the provided subset only covers part of the final linked driver.
