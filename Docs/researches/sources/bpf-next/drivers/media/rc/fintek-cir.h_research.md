# Research: sources/bpf-next/drivers/media/rc/fintek-cir.h

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/fintek-cir.h`
- Purpose: register definitions, debug helpers, protocol byte constants, and device state for the Fintek CIR driver.
- Important symbols: config-port constants, logical-device IDs, CIR register bits, RX/TX buffer constants, parser enums, and `struct fintek_dev`.
- Dependencies: spinlocks, ioctl header, rc-core-owned `struct rc_dev *`.
- Integration role: defines both SuperIO configuration space and runtime CIR stream framing used by `fintek-cir.c`.
- Risks: debug variable is declared `static int debug;` in the header and used by the C file, which makes the header tightly coupled to a single translation unit.
- Study notes: command framing (`BUF_COMMAND_HEADER`, `BUF_HW_CMD_HEADER`, `BUF_PULSE_BIT`) is “mceusb-like”, explaining the parser structure.
