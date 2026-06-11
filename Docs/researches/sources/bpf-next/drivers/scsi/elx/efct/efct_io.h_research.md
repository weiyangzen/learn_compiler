# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_io.h

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_io.h`
Purpose: defines the software IO object used by target/initiator logic, plus pool APIs and logging helpers.

Important symbols/configuration:
- Constants: `SCSI_CMD_BUF_LENGTH`, `SCSI_RSP_BUF_LENGTH`, `EFCT_NUM_SCSI_IOS`.
- `enum efct_io_type` distinguishes regular FCP IO, ELS/CT/BLS response, and abort objects.
- `struct efct_io` is the main protocol-layer state holder: node linkage, refcount, task tags, software SGL, target private state, HW binding (`hio`), callbacks, TMF data, response buffer, timeout, CS_CTL, and app id.
- `struct efct_io_cb_arg` is a tiny callback result wrapper.

Dependencies:
- Includes `efct_lio.h`, so target/LIO-private types are embedded in the generic IO object.
- Also references `union efct_hw_io_param_u` and `enum efct_hw_io_type` from the hardware layer.

Integration role:
- This is the shared IO state passed across unsolicited frame parsing, LIO target execution, SCSI data movement, and hardware dispatch.

Risks:
- Very broad struct with mixed ownership concerns; bugs can arise from stale fields across pool reuse if reset is incomplete.
- Tight inclusion on `efct_lio.h` increases layering coupling between generic IO state and target backend specifics.

Study notes:
- The most important split is `io_type` versus `hio_type`: software intent versus concrete hardware WQE type.
- `cmd_tgt`, `cmd_ini`, `seq_init`, `send_abts`, and the callback trio (`scsi_tgt_cb`, `abort_cb`, `bls_cb`) drive many state transitions.
