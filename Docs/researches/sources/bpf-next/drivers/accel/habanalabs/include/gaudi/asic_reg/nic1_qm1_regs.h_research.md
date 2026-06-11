# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm1_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic1_qm1_regs.h`
Purpose: same register-schema header as `nic1_qm0_regs.h`, but for Gaudi `NIC1_QM1`. It is another auto-generated constant table for one QMAN instance.

Important symbols/configuration: macro families are identical to `NIC1_QM0`: `GLBL_*`, `PQ_*`, `CQ_*`, `CP_*`, `ARB_*`, `CGM_*`, local-range/rate-limit/cache/indirect-APB/error registers. The visible distinction is the address window: global block starts at `0xD22000`, arbitration at `0xD22A00`, and mem-init busy at `0xD22D00`. The queue counts remain four PQs, five CQs/CP contexts, and thirty-two arbitration credit/status entries.

Dependencies/integration role: same consumption model as the other generated register headers. Driver logic can reuse the same programming sequence as `QM0` if it swaps in this header’s offsets.

Risks/study notes: this file is structurally isomorphic to `NIC1_QM0`; the main review task is validating base-address translation, not semantics. Because no symbolic relationship is encoded between `QM0` and `QM1`, duplicated driver code can easily select the wrong macro namespace. Treat it as instance-specific address data, not reusable logic.
