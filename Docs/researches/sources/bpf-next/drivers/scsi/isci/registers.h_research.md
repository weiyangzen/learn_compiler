# Research: sources/bpf-next/drivers/scsi/isci/registers.h

Source group: `group-003214-3261b755b446`
Grouped report: `Docs/researches/groups/group-003214-3261b755b446_research.md`

## `sources/bpf-next/drivers/scsi/isci/registers.h`
- Purpose: exhaustive SCU/MMIO register map and bitfield macro header for the entire isci hardware block, including SMU, SDMA, PEG/TL/LL, PTSG, VIIT/IIT, SGPIO, and AFE spaces.
- Important symbols: register structs like `struct smu_registers`, `struct scu_link_layer_registers`, `struct scu_port_task_scheduler_group_registers`, `struct scu_peg_registers`, `struct scu_registers`; bitfield generators `SCU_GEN_VALUE`, `SCU_GEN_BIT`; many `*_SHIFT`/`*_MASK` macros used by port/device/controller code.
- ABI/binary-tooling relevance: this file is effectively the hardware ABI. Struct layout and offsets must match silicon exactly; many higher-level routines program registers by taking addresses of struct members defined here.
- Dependencies: pure low-level header, but consumed widely by controller, port, PHY, task, and remote-node-context code.
- Integration role: provides the constants that let higher layers express context-post commands, VIIT entries, scheduler suspend/enable, link-layer tuning, and AFE analog overrides without hardcoding raw offsets everywhere.
- Risks: errors here are catastrophic. There are visible quality hazards, including `SCU_CLEAR_BIT(name, reg_value)` containing `((reg_value)$ ~(SCU_GEN_BIT(name)))`, which is syntactically invalid as shown, and a few suspicious helper macro names/usages nearby. Because this header is huge and mostly mechanical, drift or typo bugs are easy to miss and hard to debug.
- Study notes: focus first on the subsets actually referenced in this manifest: VIIT entry macros, `SCU_PTSxCR_GEN_BIT`, task-scheduler structs, `smu_registers.interrupt_status`, and `scu_link_layer_registers.link_layer_control` / `link_layer_hang_detection_timeout`.
