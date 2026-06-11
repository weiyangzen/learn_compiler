# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_qm_regs.h

Source group: `group-000998-c9d6daccd300`
Grouped report: `Docs/researches/groups/group-000998-c9d6daccd300_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc3_qm_regs.h`
- Purpose: auto-generated register map for the `TPC3_QM` queue-manager block, the queue/control counterpart to `tpc3_cfg_regs.h`.
- Important symbols/configuration: same five logical regions as the other QM headers: global config/protection/error state, producer queues, completion queues, command processor and fences, and arbitration/credit management, plus CGM/local-range/rate-limit and indirect APB access.
- Dependencies: C preprocessor only; intended for inclusion in platform-specific driver code that already knows required register write ordering and field encodings.
- Integration role: provides the instance-3 queue-management ABI so common driver logic can manage per-TPC work submission and completion by swapping register definitions.
- Risks: no semantic annotations for queue depth, fence meanings, or error bits; strong structural repetition means it is easy to read the wrong instance header without noticing; all register names are hardware-shaped and include inherited spelling issues like `CHOISE`.
- Study notes: this header confirms the pattern that each TPC has a paired `CFG` and `QM` register file with nearly identical layouts across instances and only base-address changes. That is the key organizing principle visible in this subset.
