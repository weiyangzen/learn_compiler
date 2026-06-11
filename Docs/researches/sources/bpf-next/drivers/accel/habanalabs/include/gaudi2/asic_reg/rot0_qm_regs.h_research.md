# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_regs.h

Source group: `group-001006-3617432cca70`
Grouped report: `Docs/researches/groups/group-001006-3617432cca70_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/rot0_qm_regs.h`
Purpose: full MMIO address map for rotator-0’s queue manager (`ROT0_QM`).

Important symbols/configuration: the file covers global config/error registers, four producer queues (`PQ_*_0..3`), five completion queues (`CQ_*_0..4`), completion message base addresses, fences/counters, command processor (`CP_*`) status and inputs, PQC buffers, arbitration (`ARB_*`) including weights and per-master credit state, ARC-specific CQ path, address overrides, engine/QM base addresses, SEI status/mask, error address/data capture, rate-limiter/perf counters, and indirect APB gateway registers.

Dependencies: structurally matches count macros in `gaudi2.h` (`NUM_OF_PQ_PER_QMAN = 4`, `NUM_OF_CQ_PER_QMAN = 5`, `NUM_OF_CP_PER_QMAN = 5`). It also integrates with `rot0_qm_arc_aux_regs.h`, `rot0_qm_axuser_nonsecured_regs.h`, and `rot0_qm_cgm_regs.h`.

Integration role: this is the submission/completion backbone for the rotator engine. It defines the host-visible queueing ABI, fence/barrier machinery, arbitration policy, CP execution state, and ARC interaction points.

Risks: queue indices and register families are repetitive; bugs in loop bounds or wrong queue-type assumptions are easy. Many registers are clearly runtime-critical, so bad programming could deadlock submission or corrupt completion handling. The indirect APB gateway adds another layer where addressing mistakes are costly.

Study notes: the file breaks down cleanly into global/Q state, CQ/CP state, PQC staging, arbitration, ARC CQ bridge, and perf/error handling. `gaudi2.h` is the best visible cross-check for queue counts.
