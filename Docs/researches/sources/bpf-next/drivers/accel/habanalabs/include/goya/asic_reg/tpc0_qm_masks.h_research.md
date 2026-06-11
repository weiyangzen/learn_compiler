# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_masks.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc0_qm_masks.h`
Purpose: auto-generated bitfield definitions for `TPC0_QM`, labeled `QMAN`, the queue manager block for TPC0.

Important symbols/configuration: `GLBL_CFG*`, `GLBL_PROT`, `GLBL_ERR_CFG`, and status fields match the command-queue style global control plane; `PQ_*` fields describe producer queue base/size/indices, push descriptors, inflight counters, and rate limiting; `CQ_*` defines the completion queue with a nearly identical structure; CP/LDMA/fence/status fields mirror the command processor control surface also seen in `CMDQ`.

Dependencies/integration role: used with `tpc0_qm_regs.h` to program the queue manager MMIO interface. The structural similarity with `TPC0_CMDQ` suggests common firmware/driver abstractions can target both blocks.

Risks: two queue domains exist here (`PQ` and `CQ`), so using the wrong macro family is easy; direct manipulation of queue indices and push descriptors is error-prone; protection and error-stop policies can stall the block if misconfigured.

Study notes: this header effectively documents the full queue manager programming model: global enable/error behavior, producer queue submission path, completion queue handling, then CP support plumbing.
