# Research: sources/bpf-next/arch/mips/dec/prom/dectypes.h

Source group: `group-000771-bb92952b13b2`
Grouped report: `Docs/researches/groups/group-000771-bb92952b13b2_research.md`

## `sources/bpf-next/arch/mips/dec/prom/dectypes.h`
Purpose: firmware/board type numeric constants used when decoding DEC PROM system IDs. Key symbols: `DS2100_3100`, `DS5000_200`, `DS5000_1XX`, `DS5000_2X0`, `DS5000_XX`, `DS5100`, etc. Integration: included by `identify.c` to translate PROM `systype` values into Linux `mips_machtype`. Study note: values are firmware-facing IDs, not Linux machine IDs.
