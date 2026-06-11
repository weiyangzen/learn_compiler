# Research: sources/bpf-next/drivers/target/target_core_spc.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_spc.c`
- Purpose: SPC/SBC-facing emulation layer for common SCSI control commands in target core. It parses selected CDBs (`spc_parse_cdb()`), builds INQUIRY/VPD/MODE SENSE/REQUEST SENSE/REPORT LUNS responses, and advertises supported opcodes for REPORT SUPPORTED OPERATION CODES.
- Important symbols/configuration:
  - INQUIRY/VPD: `spc_emulate_inquiry_std()`, `spc_emulate_evpd_*()`, `evpd_handlers[]`.
  - MODE SENSE/SELECT: `modesense_handlers[]`, `spc_emulate_modesense()`, `spc_emulate_modeselect()`.
  - REPORT SUPPORTED OPERATION CODES: large `target_opcode_descriptor` table in `tcm_supported_opcodes[]`, plus enable predicates like `tcm_is_unmap_enabled()`, `tcm_is_pr_enabled()`, `spc_rsoc_enabled()`.
  - ALUA / PI / thin provisioning / atomic-write capability bits are derived from `se_device.dev_attrib`, `se_session.sup_prot_ops`, `lun->lun_tg_pt_gp`, and `tpg->proto_id`.
- Dependencies:
  - Heavy use of transport helpers (`transport_kmap_data_sg()`, `target_complete_cmd_with_length()`), ALUA (`target_emulate_report_target_port_groups`, target port groups), PR/XCOPY entry points, and backend `transport` ops such as `get_device_type()`, `get_blocks()`, `get_io_min()`, `get_io_opt()`.
  - Uses RCU for `lun->lun_tg_pt_gp` and locks for ALUA LU group and LBA map reads.
- Integration role: this file is the control-plane protocol surface between frontend fabrics and backend device attributes. `spc_parse_cdb()` wires opcodes to executor callbacks and computes expected transfer sizes; the various emulation helpers materialize standards-compliant metadata from live target-core state.
- Risks:
  - Buffer shaping is manual and offset-heavy, especially VPD 0x83 and RSOC encoding; regressions here are easy if descriptor lengths or padding rules change.
  - Feature advertisement is conditional in many places; mismatches between reported support and actual backend/fabric capability would be protocol-visible.
  - `MODE SELECT` validation is strict byte-for-byte against emulated pages, so any future writable mode-page support will need explicit changes.
- Study notes:
  - Start with `spc_parse_cdb()` to see which SPC opcodes are handled locally versus delegated.
  - Then trace `spc_emulate_inquiry()` and `spc_emulate_report_supp_op_codes()`; they expose most of the target capability model.
  - The opcode descriptor table is also a compact inventory of what target-core intends to advertise.
