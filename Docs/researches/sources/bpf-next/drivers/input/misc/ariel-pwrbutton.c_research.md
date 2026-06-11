# Research: sources/bpf-next/drivers/input/misc/ariel-pwrbutton.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/ariel-pwrbutton.c`
- Purpose: SPI power-button driver for the Dell Wyse 3020 “Ariel” embedded controller input path.
- Important symbols: packed `struct ec_input_response`, header decode macros `RESP_COUNTER/SIZE/TYPE`, `ec_input_read()`, and IRQ handler `ec_input_interrupt()`.
- Dependencies: SPI core and Linux input.
- Integration role: issues a fixed 5-byte SPI read request, tracks EC message counters, accepts keyboard-like response types, and maps scan codes `0x74`/`0xf4` to `KEY_POWER` press/release.
- Risks: only one key is supported; non-keyboard message types and unknown scan codes are discarded; no retry/recovery path beyond logging.
- Study notes: message counter filtering is the key correctness detail, preventing duplicate processing of stale EC responses.
