# Research: sources/bpf-next/include/dt-bindings/mfd/atmel-flexcom.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/atmel-flexcom.h`
Purpose: DT mode constants for Atmel Flexcom multi-function controllers. Important symbols: `ATMEL_FLEXCOM_MODE_USART`, `..._SPI`, `..._TWI`. Dependencies/integration: used by DT to select which child/driver personality a Flexcom instance exposes. Risks/study notes: values are small but semantically exclusive; mismatches will route the IP to the wrong subsystem.
