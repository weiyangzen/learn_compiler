# Research: sources/bpf-next/drivers/scsi/qedf/Kconfig

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/Kconfig`
- Purpose: Kconfig entry that gates building the QLogic FastLinQ FCoE initiator driver.
- Important symbols/config: `config QEDF` as a tristate; dependencies on `PCI`, `SCSI`, `QED`, `LIBFC`, `LIBFCOE`; selected subfeatures `QED_LL2` and `QED_FCOE`.
- Dependencies: ties the driver to the QED NIC core plus libfc/libfcoe protocol stacks; build availability depends on that ecosystem being enabled.
- Integration role: the feature switch for the whole `drivers/scsi/qedf/` subtree and its firmware helper objects.
- Risks: this file is small, but the config coupling is strict; any mismatch between QEDF and QED feature selections will surface as build/link issues rather than runtime logic here.
- Study notes: use it as the top-level dependency map before reading the implementation files.
