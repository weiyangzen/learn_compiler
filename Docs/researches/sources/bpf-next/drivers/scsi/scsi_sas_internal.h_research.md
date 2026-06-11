# Research: sources/bpf-next/drivers/scsi/scsi_sas_internal.h

Source group: `group-003274-f4e9714274af`
Grouped report: `Docs/researches/groups/group-003274-f4e9714274af_research.md`

## `sources/bpf-next/drivers/scsi/scsi_sas_internal.h`
- Purpose: internal SAS transport declaration that packages transport template state, function tables, and per-object sysfs attribute storage.
- Important symbols: `struct sas_internal` contains `scsi_transport_template`, pointers to SAS function templates, fixed-size arrays of `device_attribute`, transport containers, and null-terminated attribute pointer arrays for hosts, PHYs, ports, rphys, end devices, and expanders.
- Configuration/detail: attribute counts are compile-time constants (`SAS_HOST_ATTRS`, `SAS_PHY_ATTRS`, etc.), which size both the backing storage and the exported pointer arrays.
- Integration role: bridges SAS transport-specific metadata into generic SCSI transport/sysfs infrastructure; `to_sas_internal()` recovers the enclosing object from a transport template pointer.
- Risks/study notes: array sizes are hard-coded and must stay synchronized with the actual attribute population logic elsewhere; a mismatch would be structural rather than type-checked.
