# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_regs.h

Source group: `group-000997-5f99aad84409`
Grouped report: `Docs/researches/groups/group-000997-5f99aad84409_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_regs.h`
- Auto-generated MMIO address map for the `TPC0_QM` queue-manager hardware block.
- The opening range maps global QM control and status registers: configuration, security properties, error/status reporting, and per-status/message-enable instances.
- Producer queues are laid out as indexed banks `_0..3` for base, size, PI/CI, config, AXI user, and status. Completion queues are similar but `_0..4`, reflecting five CQ instances with per-instance pointer, size, control, status, and IFIFO counters.
- Command processor resources are also five-way indexed: message base addresses 0..3 per engine, LDMA offsets, fence read data/counters, status, current instruction pointers, barriers, debug, and AR/AW user fields.
- A large arbitration block starts at `mmTPC0_QM_ARB_CFG_0` and includes WRR weights, 32-entry master credit/choice-offset/status tables, message/user properties, base addresses, error causes, and scheduler state. This is the densest and most scheduler-specific region in the file.
- The tail of the map contains CGM, local-range, strict-priority, rate-limit, AX cache, indirect APB gateway, and global error-address/data registers.
- Dependency is direct on [`tpc0_qm_masks.h`](sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc0_qm_masks.h) for interpreting register contents and composing writes.
- Integration role: this file is the fixed numeric layout used by the driver to program queues, poll queue/CP state, inspect arbitration, and retrieve fault context. It is the hardware-facing half of the queue-management ABI.
- Risks: the heavy use of indexed register families means off-by-one and wrong-bank bugs are plausible, especially because PQ uses 4 instances while CQ/CP use 5. The flat macro list also obscures higher-level structure, so consumers must know which index space each family belongs to. Any tooling or codegen that assumes contiguous semantics across families would be fragile.
- Study notes: the file is easiest to read as contiguous regions rather than individual macros: global control, PQ bank, CQ bank, CP bank, arbitration bank, then low-level support/configuration. Cross-reference the masks file whenever a register name is not self-describing.
