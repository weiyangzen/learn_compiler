# Research: sources/bpf-next/arch/powerpc/include/asm/mce.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/mce.h`
Machine check exception data-model and API header. It defines severity/initiator/type/class enums, detailed union payloads inside `struct machine_check_event`, queue container `struct mce_info`, and helpers/prototypes for saving, fetching, printing, processing, notifier registration, irq-work, and early real-mode recovery handlers. Integration role is standardized capture/reporting of PPC machine-check state across kernel, notifier, and possibly guest contexts. Risk/study note: event structs are effectively diagnostic ABI; changes must preserve producer/consumer agreement, especially around bitfields and optional address fields.
