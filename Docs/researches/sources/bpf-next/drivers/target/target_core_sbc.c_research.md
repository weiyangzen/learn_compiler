# Research: sources/bpf-next/drivers/target/target_core_sbc.c

Source group: `group-003358-9e675b381a62`
Grouped report: `Docs/researches/groups/group-003358-9e675b381a62_research.md`

## `sources/bpf-next/drivers/target/target_core_sbc.c`
Core SCSI Block Commands parser/emulation layer for target-core block devices. It validates CDBs, computes transfer sizes/LBAs, wires commands to backend `exec_cmd_ops`, and emulates some standard SBC commands in-core.

Important symbols: `sbc_parse_cdb` as the main dispatcher; emulators such as `sbc_emulate_readcapacity`, `sbc_emulate_readcapacity_16`, `sbc_emulate_startstop`, `sbc_execute_unmap`, and `sbc_emulate_noop`; write-same helpers; COMPARE AND WRITE path (`sbc_compare_and_write`, `compare_and_write_callback`, `compare_and_write_do_cmp`); and T10-PI helpers (`sbc_check_prot`, `sbc_set_prot_op_checks`, `sbc_dif_generate`, `sbc_dif_verify`, `sbc_dif_copy_prot`).

Dependencies are target-core command infrastructure, backend-provided `exec_cmd_ops`, SPC-layer parsing (`spc_parse_cdb`), ALUA/report-referrals emulation, and kernel CRC/T10-PI helpers. This file is backend-agnostic: real I/O is delegated through `ops->execute_rw`, `execute_unmap`, `execute_write_same`, `execute_sync_cache`, etc.

Integration role: every SBC-like backend uses this as the common front end. It transforms wire CDBs into normalized `se_cmd` fields (`t_task_lba`, `data_length`, protection metadata, flags) and sets `cmd->execute_cmd` to either an emulation helper or a backend callback.

Risks: many command families share common checks, so subtle field interpretation bugs can affect several opcodes. Protection handling mutates `cmd->data_length` when protection bytes are present. COMPARE AND WRITE is especially stateful: it serializes through `dev->caw_sem`, issues a read first, compares SG payloads, then rewrites the command state for the write phase.

Study notes: read `sbc_parse_cdb` as a table-driven decoder. The most important subtopics are LBA/sector extraction helpers, `sbc_check_prot` for T10-PI semantics, and the special multi-phase flows for `UNMAP`, `WRITE SAME`, and `COMPARE AND WRITE`.
