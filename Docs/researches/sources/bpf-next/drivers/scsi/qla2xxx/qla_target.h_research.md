# Research: sources/bpf-next/drivers/scsi/qla2xxx/qla_target.h

Source group: `group-003269-3f5ce47fc13d`
Grouped report: `Docs/researches/groups/group-003269-3f5ce47fc13d_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/qla_target.h`
- Purpose: shared target-mode contract for `qla2xxx`, defining firmware IOCB layouts, target/initiator mode constants, command/session state, and the callback ABI between low-level target code and the TCM fabric module.
- Important symbols/config: `QLA2XXX_TARGET_MAGIC` / `QLA2XXX_INITIATOR_MAGIC` version gates; initiator mode enums/strings; handle-marking bits like `CTIO_COMPLETION_HANDLE_MARK`; IOCB entry types (`ATIO_TYPE7`, `CTIO_TYPE7`, ABTS types); packed firmware structs such as `atio_from_isp`, `ctio7_to_24xx`, `nack_to_isp`, `abts_*`.
- Dependencies: pulls in `qla_def.h`, `qla_dsd.h`, and later `target/target_core_base.h`; uses kernel endian types, scatterlists, workqueues, lists, atomics, and Fibre Channel ID types defined elsewhere.
- Integration role: this header is the boundary between firmware queue handling and higher target logic. `struct qla_tgt_func_tmpl` is the key interface that `tcm_qla2xxx.c` fills in so `qla_target.c` can delegate session lookup, command allocation, TMR handling, DIF handling, and frees.
- Risks: strongly ABI-sensitive packed layouts and endian fields; many bitfields/macros encode firmware protocol assumptions; comments document locking rules but enforcement is external; helpers like `fcpcmd_is_corrupted()` / `adjust_corrupted_atio()` show the code must tolerate malformed firmware input.
- Study notes: focus first on `qla_tgt`, `qla_tgt_cmd`, `qla_tgt_mgmt_cmd`, `qla_tgt_srr`, and `qla_tgt_func_tmpl`; then trace ATIO -> CTIO -> completion paths using the IOCB structs and `TRC_*` flags.
