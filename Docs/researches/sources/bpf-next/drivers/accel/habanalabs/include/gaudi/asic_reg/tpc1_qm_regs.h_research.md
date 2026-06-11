# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc1_qm_regs.h

Source group: `group-000998-c9d6daccd300`
Grouped report: `Docs/researches/groups/group-000998-c9d6daccd300_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc1_qm_regs.h`
- Purpose: auto-generated register map for the `TPC1_QM` queue-manager (`QMAN`) block, covering submission queues, completion queues, command processor state, arbitration, and global QoS/error controls.
- Important symbols/configuration: `GLBL_*` registers for top-level config, protection, secure/non-secure properties, status, and error reporting; `PQ_*` for producer queues 0-3; `CQ_*` for completion queues 0-4 including pointer, size, control, status, and FIFO counters; `CP_*` for command-processor message bases, LDMA offsets, fence counters/data, current instruction, barriers, and AXI user fields; `ARB_*` for arbitration policy, weights, credits, queue choice, message routing, and error status; `CGM_*`, local-range, rate-limit, indirect gateway APB, and error-address registers.
- Dependencies: pure macro header used by driver MMIO code; relies on external code for register semantics, synchronization, and field packing.
- Integration role: this header defines the programming surface for queue submission and completion around TPC1. It is the control-plane companion to `tpc1_cfg_regs.h`: CFG programs tensors/kernel state, QM schedules and tracks work.
- Risks: queue and arbitration programming is stateful, so wrong offsets can corrupt rings or stall execution; multiple repeated banks (`_0`..`_4`, `_0`..`_31`) increase indexing error risk; visible spellings such as `ARB_CHOISE_*` indicate software must match hardware names rather than “fix” them.
- Study notes: the file cleanly decomposes into global, PQ, CQ, CP, and ARB regions. `TPC2_QM` and `TPC3_QM` mirror this layout with a fixed address stride, suggesting per-instance replication of one QMAN IP block.
