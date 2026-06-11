# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm1_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm1_regs.h`
Purpose: auto-generated register definitions for `NIC4_QM1`, the second QMAN instance under NIC4.

Important symbols/configuration: macro inventory matches `NIC4_QM0` exactly, including global config, queue descriptors/state, CP message and fence plumbing, arbitration weights/credits/errors, and the closing CGM/local-range/rate-limit/cache/APB/error registers. The entire map is shifted to the `0xDE2000` base region, with arbitration beginning at `0xDE2A00` and `GLBL_MEM_INIT_BUSY` at `0xDE2D00`.

Dependencies/integration role: provides the instance-local address constants that shared queue-manager logic would need when targeting NIC4’s `QM1` window. No visible coupling beyond inclusion in C source.

Risks/study notes: this header is best treated as address metadata, not behavioral documentation. Since all eight files share the same schema, reviewers should focus on base-address correctness, instance naming, and whether calling code cleanly abstracts over the duplicated macro namespaces.
