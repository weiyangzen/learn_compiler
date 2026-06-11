# Research: sources/bpf-next/drivers/soc/qcom/kryo-l2-accessors.c

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/qcom/kryo-l2-accessors.c`
- Purpose: serialized indirect access helpers for Kryo L2 registers via ARM64 system registers.
- Important symbols: `kryo_l2_set_indirect_reg()`, `kryo_l2_get_indirect_reg()`, global `l2_access_lock`, sysreg definitions `L2CPUSRSELR_EL1` and `L2CPUSRDR_EL1`.
- Dependencies/integration: ARM64-only low-level helper used by other Qualcomm code that needs indirect L2 register access; relies on barriers (`isb()`) and a raw spinlock for ordering/serialization.
- Risks/study notes: this file intentionally provides only transport/ordering, not policy. Callers remain responsible for register meaning, CPU affinity assumptions, and any higher-level synchronization with device state.
