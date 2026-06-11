# Research: sources/bpf-next/include/linux/fsl/ptp_qoriq.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/ptp_qoriq.h`
Purpose: QorIQ PTP hardware clock register map and driver-facing API.
Key symbols/config: register-group structs, register offsets, extensive timer/event bit definitions, `struct ptp_qoriq_registers`, `struct ptp_qoriq`, endian-specific read/write helpers, and driver APIs for init/free/adjtime/enable/ISR.
Dependencies/integration: PTP clock framework, IRQ handling, and SoC-specific timer hardware.
Risks/study notes: `struct ptp_qoriq` stores function pointers for endian-specific access, so callers should follow that abstraction consistently. Feature booleans (`extts_fifo_support`, `fiper3_support`, `etsec`) imply hardware variant branching in implementation.
