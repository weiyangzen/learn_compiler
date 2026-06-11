# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_qm_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/mme2_qm_regs.h`
- Auto-generated register map for the `MME2_QM` queue manager (`Prototype: QMAN`), covering submission queues, completion queues, control-processor state, arbitration, clock gating, QoS/rate limiting, indirect APB access, and global error capture.
- Important groups are `GLBL_*` for enable/protection/error/security state, `PQ_*_{0..3}` for producer queues, `CQ_*_{0..4}` for completion queues, `CP_*` for message bases, LDMA offsets, fence counters, current instruction, and barrier/debug state, plus `ARB_*` for arbitration and credits.
- The presence of `*_ARUSER_31_11`, secure/non-secure properties, and `GLBL_AXCACHE` shows that queue traffic carries AXI/MMU attributes, so this header participates in memory-translation and protection setup as well as scheduling.
- Integration role: code submitting work to MME2 likely programs PQ/CQ/CP registers here, then uses the MME control registers from the companion `mme2_ctrl_regs.h` to describe the actual operation payload.
- Risks and study notes: this file gives only addresses, not bit layouts; consumers need matching masks or rigid helper code. Repeated indexed banks and spec-spelling artifacts like `CHOISE` make copy/paste mistakes plausible, especially when correlating queue, CP, and arbiter registers.
