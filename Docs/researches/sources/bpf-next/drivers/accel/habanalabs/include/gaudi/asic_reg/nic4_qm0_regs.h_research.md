# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm0_regs.h

Source group: `group-000993-f7563107bbca`
Grouped report: `Docs/researches/groups/group-000993-f7563107bbca_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic4_qm0_regs.h`
Purpose: generated register-offset catalog for Gaudi `NIC4_QM0` QMAN.

Important symbols/configuration: same canonical QMAN layout, with base `0xDE0000`. Key visible subregions are `GLBL_*` for top-level enable/protection/security/status/error capture, `PQ_*` producer queues, `CQ_*` completion queues and pointer/status mirrors, `CP_*` for command-processor state and DMA/message/fence infrastructure, `ARB_*` for weighted round-robin and credit accounting, and the tail-end CGM/range/rate-limit/cache/APB/error registers.

Dependencies/integration role: used by device code that directly touches the `NIC4_QM0` hardware aperture. It is standalone data and does not itself impose any runtime logic.

Risks/study notes: because the file is machine-generated, manual fixes are inappropriate; any discrepancy should be corrected at the generator/source-of-truth level. For study, the most useful observation is that every functional block retains the same relative offsets seen in prior NIC/QM headers, making cross-instance reasoning straightforward.
