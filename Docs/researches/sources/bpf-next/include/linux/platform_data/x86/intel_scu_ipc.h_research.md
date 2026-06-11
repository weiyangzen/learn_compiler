# Research: sources/bpf-next/include/linux/platform_data/x86/intel_scu_ipc.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/intel_scu_ipc.h`
Purpose: public registration and command API for Intel SCU IPC devices. Key symbols: `intel_scu_ipc_data`, register/devm registration helpers, dev-get/put helpers, read/write/update functions, and command submission APIs. Integration role is the primary contract for drivers using the SCU IPC mailbox device. Risks/study: ownership is explicit via returned `intel_scu_ipc_dev *`; command helpers separate “with size” vs simple inferred-size usage.
