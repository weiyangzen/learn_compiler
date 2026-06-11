# Research: sources/bpf-next/drivers/tty/serial/dz.h

Source group: `group-003381-af43651432d7`
Grouped report: `Docs/researches/groups/group-003381-af43651432d7_research.md`

## `sources/bpf-next/drivers/tty/serial/dz.h`
- Header for the DZ driver defining register bits, per-line constants, baud encodings, register offsets, and queue sizing constants.
- Important symbols: CSR flags (`DZ_TRDY`, `DZ_RIE`, `DZ_MSE`, `DZ_CLR`), RX error bits (`DZ_OERR`, `DZ_FERR`, `DZ_PERR`, synthetic `DZ_BREAK`), line extractors `LINE`/`UCHAR`, and LPR baud/format encodings.
- Dependencies/integration: consumed directly by `dz.c`; encodes the hardware register ABI the driver writes and interprets.
- Risks/study notes: register offsets intentionally overlap by access mode (`DZ_RBUF` vs `DZ_LPR`, `DZ_MSR` vs `DZ_TDR`); `DZ_BREAK` is a software-only flag layered onto framing-error handling, not a native hardware bit.
