# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_masks.h

Source group: `group-000997-5f99aad84409`
Grouped report: `Docs/researches/groups/group-000997-5f99aad84409_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_masks.h`
- Auto-generated bitfield definitions for the `TPC0_QM` queue-manager block. This is the field-level companion to the queue-manager register-address file.
- The global control area defines enable/stop/flush state for producer queues, completion queues, and command processors: `GLBL_CFG0`, `GLBL_CFG1`, `GLBL_PROT`, `GLBL_ERR_CFG`, `GLBL_STS0`, `GLBL_STS1`, and message-enable registers.
- Security and transaction tagging are explicit: `GLBL_SECURE_PROPS_*`, `GLBL_NON_SECURE_PROPS_*`, `ARB_MSG_AWUSER_*`, and per-queue `*_ARUSER_31_11` fields expose ASID/MMBP and AXI user propagation.
- Queue programming fields are simple value carriers: PQ/CQ base low/high, size, producer/consumer indices, credit limits, max inflight counts, completion queue pointers/sizes/control words, and IFIFO counters.
- Command processor fields cover message base addresses, LDMA offsets, fence readback/counters, processor status, current instruction pointers, and barrier/debug controls. These are the most operationally important symbols for diagnosing queue execution.
- Arbitration is a major sub-block: `ARB_CFG_*`, WRR weights, available credits, choice push offsets, slave/master enable maps, quiet period/watchdog, message inflight limit, state/fullness/error/status registers, and credit status. This exposes scheduler policy rather than just queue storage.
- Clock-gating and throughput shaping appear in `CGM_*`, `HBW_RD_RATE_LIM_CFG_*`, and `LBW_WR_RATE_LIM_CFG_*`. Indirect APB gateway registers (`IND_GW_APB_*`) suggest a secondary access path for subcomponents.
- Dependency is paired with [`tpc0_qm_regs.h`](sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_regs.h); consumers need both address and field metadata. There is also conceptual overlap with `TPC0_CFG` because QM ultimately feeds TPC execution state, but that linkage is not encoded directly in this file.
- Integration role: this is the queue-manager control ABI for driver code that schedules work, handles completions, propagates security context, and diagnoses scheduler/fence errors.
- Risks: many fields are multi-instance templates collapsed into generic names, so callers must map them to the correct indexed register themselves. Error/status fields are dense and easy to misread, especially the separate `_4` variants. Arbitration/security fields have reserved semantics not enforced here, so incorrect programming can silently alter ordering, isolation, or error behavior.
- Study notes: organize the file mentally as five domains: global enable/error state, PQ/CQ programming, CP/fence/message plumbing, arbitration, and power/rate-limit/indirect-access support. The bitfields are mostly plain masks; the complexity comes from choosing the right indexed register instance.
