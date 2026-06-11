# Research: sources/bpf-next/arch/arm/include/asm/hardware/ioc.h

Source group: `group-000692-6d084011f515`
Grouped report: `Docs/researches/groups/group-000692-6d084011f515_research.md`

## `sources/bpf-next/arch/arm/include/asm/hardware/ioc.h`
Purpose: register offsets and raw access macros for the Acorn IOC chip. Key symbols are `ioc_readb/ioc_writeb` and interrupt/timer register offsets. Integration role is low-level board support on classic Acorn hardware. Risks/study: raw access is intentionally minimal and assumes pre-defined `IOC_BASE`.
