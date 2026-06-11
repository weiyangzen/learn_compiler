# Research: sources/bpf-next/drivers/scsi/qedf/Makefile

Source group: `group-003253-04cce0998fc4`
Grouped report: `Docs/researches/groups/group-003253-04cce0998fc4_research.md`

## `sources/bpf-next/drivers/scsi/qedf/Makefile`
- Purpose: object list for the QEDF driver and conditional inclusion of debugfs support.
- Important symbols/config: `obj-$(CONFIG_QEDF) := qedf.o`; core object aggregation in `qedf-y`; optional `qedf_debugfs.o` under `CONFIG_DEBUG_FS`.
- Dependencies: directly mirrors `CONFIG_QEDF` and assumes the listed compilation units provide the full driver, including the firmware helper objects in this work item.
- Integration role: shows where `drv_scsi_fw_funcs.*` and `drv_fcoe_fw_funcs.*` fit: they are linked into the monolithic `qedf.o` rather than built as standalone libraries.
- Risks: build composition is straightforward; the main value is revealing layering, not behavior. Missing or reordered object dependencies would affect link-time symbol resolution.
- Study notes: useful as a roadmap for what the rest of the QEDF driver probably contains, especially that these helper files are support code under `qedf_main/io/fip/els`.
