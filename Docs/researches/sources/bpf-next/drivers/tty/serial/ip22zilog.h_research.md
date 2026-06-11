# Research: sources/bpf-next/drivers/tty/serial/ip22zilog.h

Source group: `group-003382-f391d794ea72`
Grouped report: `Docs/researches/groups/group-003382-f391d794ea72_research.md`

## `sources/bpf-next/drivers/tty/serial/ip22zilog.h`
- Purpose: hardware ABI header for the IP22 Zilog driver: register layout, endian-sensitive channel struct, baud/divisor macros, and Z8530 register/bit definitions.
- Important symbols/config: `struct zilog_channel`, `struct zilog_layout`, `NUM_ZSREGS`, `BPS_TO_BRG()`/`BRG_TO_BPS()`, WR/RR register numbers `R0..R15`, and all control/status bit definitions used by the driver.
- Dependencies: only `asm/byteorder.h` for layout selection; otherwise it is a pure register-definition header consumed by `ip22zilog.c`.
- Integration role: defines the binary contract between the driver and the IP22 Zilog MMIO block, including channel ordering and access alignment.
- Risks: this file bakes in endian-specific packing and many magic register constants; any mismatch with platform wiring would break the driver globally. Because the driver shadows raw register bytes, these constants are effectively part of its serialized hardware state.
- Study notes: use this header as the map while reading `__load_zsregs()`, interrupt decoding via RR3, and modem/error handling via RR0/RR1.
