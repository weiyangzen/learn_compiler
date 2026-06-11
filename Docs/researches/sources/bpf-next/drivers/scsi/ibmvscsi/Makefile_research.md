# Research: sources/bpf-next/drivers/scsi/ibmvscsi/Makefile

Source group: `group-003207-09104e54825d`
Grouped report: `Docs/researches/groups/group-003207-09104e54825d_research.md`

## `sources/bpf-next/drivers/scsi/ibmvscsi/Makefile`
Purpose: minimal Kbuild fragment selecting which IBM virtual SCSI-related objects are built.

Important symbols/configuration:
- `obj-$(CONFIG_SCSI_IBMVSCSI) += ibmvscsi.o`
- `obj-$(CONFIG_SCSI_IBMVFC) += ibmvfc.o`

Dependencies:
- Controlled entirely by Kconfig symbols `CONFIG_SCSI_IBMVSCSI` and `CONFIG_SCSI_IBMVFC`.

Integration role:
- This is the build-system entry point for the `drivers/scsi/ibmvscsi` directory subset shown here; it decides whether the IBM virtual SCSI and IBM virtual FC drivers are linked.

Risks:
- No local logic beyond Kbuild selection is visible here.

Study notes:
- Useful mainly as build-context metadata; no runtime behavior is defined in this file.
