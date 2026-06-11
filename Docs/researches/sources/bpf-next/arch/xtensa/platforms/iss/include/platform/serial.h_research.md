# Research: sources/bpf-next/arch/xtensa/platforms/iss/include/platform/serial.h

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/serial.h`
- Purpose: minimal serial header shim for ISS.
- Key symbols/config: defines `BASE_BAUD 0` only, to satisfy generic early-serial code expectations.
- Dependencies/integration: included where 8250-style serial constants are required even though ISS has no real UART.
- Risks/study notes: purely compatibility glue.
