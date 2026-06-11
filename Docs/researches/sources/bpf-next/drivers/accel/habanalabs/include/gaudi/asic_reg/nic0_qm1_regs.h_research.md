# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm1_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm1_regs.h`
- Auto-generated MMIO address map for NIC0 queue-manager instance 1, structurally identical to `nic0_qm0_regs.h` but rebased to `0xCE2000`.
- Every major register family from QM0 is present here with the same symbolic suffixes and relative ordering: global config/status, PQ/CQ banks, CP message/fence/debug state, arbiter credits, CGM/rate-limit, and indirect gateway/error capture.
- The visible one-to-one symbol correspondence means software can study QM0 and QM1 together as the same hardware interface instantiated twice; offset-driven helpers are a better fit than duplicated per-instance logic.
- Integration role: this header provides the second NIC0 QMAN endpoint, enabling independent queue-manager programming for another channel/path while preserving the same programming model as QM0.
- Risks and study notes: the similarity to QM0 is both the feature and the hazard. Without a paired QM1 mask header in the prompt, field semantics must be taken from shared naming/offset structure or external definitions, and wrong-instance register writes would be hard to spot in review.
