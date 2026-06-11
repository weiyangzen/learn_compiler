# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_regs.h

Source group: `group-000992-94ae7341e77c`
Grouped report: `Docs/researches/groups/group-000992-94ae7341e77c_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/nic0_qm0_regs.h`
- Auto-generated MMIO address map for NIC0 queue-manager instance 0, with a full QMAN layout rooted at `0xCE0000`.
- The structure matches the mask header exactly: `GLBL_*`, `PQ_*_{0..3}`, `CQ_*_{0..4}`, `CP_*`, `ARB_*`, `CGM_*`, rate-limit, AX cache, indirect APB, and error-address registers all exist as concrete MMIO targets.
- Integration role: this is the register-address side of NIC submission/completion/control programming, while `nic0_qm0_masks.h` provides the field packing/unpacking needed to use these addresses safely.
- The repeated banks show the hardware shape clearly: four producer queues, five completion/control contexts, multiple fence counters, and a sizable arbiter/credit matrix for message routing.
- Risks and study notes: because the layout is large and repetitive, instance/base mistakes are easy; pairing the wrong register header with the wrong mask set or confusing it with `MME2_QM` would silently program valid but incorrect addresses.
