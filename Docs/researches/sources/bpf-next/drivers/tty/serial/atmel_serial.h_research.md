# Research: sources/bpf-next/drivers/tty/serial/atmel_serial.h

Source group: `group-003380-97bfef119cab`
Grouped report: `Docs/researches/groups/group-003380-97bfef119cab_research.md`

## `sources/bpf-next/drivers/tty/serial/atmel_serial.h`
- Purpose: register/bitfield header for the Atmel USART/UART block, including classic control/status registers plus FIFO, timeout, ISO7816, and version-identification fields.
- Important symbols/config: `ATMEL_US_CR/MR/IER/CSR/BRGR/RTOR/TTGR/FMR/...`, field helpers via `FIELD_PREP/FIELD_GET`, mode encodings (`NORMAL`, `RS485`, `HWHS`, `ISO7816_T0/T1`), fractional baud support (`ATMEL_US_FP_MASK/OFFSET`), FIFO threshold macros, and IP identification registers (`ATMEL_US_NAME`, `ATMEL_US_VERSION`).
- Dependencies: only `<linux/bitfield.h>`; this file is the register ABI description that the C driver builds on.
- Integration role: enables the driver to write readable register code rather than open-coded constants, especially for mode programming and FIFO threshold setup in `atmel_serial.c`.
- Risks/study notes: several registers/fields are variant-specific (`ATMEL_US_RTOR` vs `ATMEL_UA_RTOR`, FIFO registers, fractional baud fields), so correct interpretation depends on the capability detection done in the C driver rather than the header alone.
