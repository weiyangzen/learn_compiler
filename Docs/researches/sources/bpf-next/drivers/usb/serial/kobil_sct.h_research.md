# Research: sources/bpf-next/drivers/usb/serial/kobil_sct.h

Source group: `group-003454-671adc104bed`
Grouped report: `Docs/researches/groups/group-003454-671adc104bed_research.md`

## `sources/bpf-next/drivers/usb/serial/kobil_sct.h`

- Purpose: request/value constant header for KOBIL smart-card devices.
- Important symbols/configuration: request IDs for baud/parity/stop-bit setup, status-line control, status-line queries, queue purges, and misc version queries. Encoded values like `SUSBCR_SBR_*`, `SUSBCR_SPASB_*`, and `SUSBCR_SSL_*` are combined by `kobil_sct.c`.
- Integration role: `kobil_open()`, `kobil_set_termios()`, `kobil_tiocmset()`, and `kobil_ioctl()` all build their control transfers from this header.
- ABI/tooling relevance: the header effectively describes the device control protocol surface exposed by the driver; it is the reference for interpreting the vendor command/value pairs.
- Risks: line-state flags include both edge and level-style semantics, but the driver only checks a subset. Unsupported commands are filtered in code, not here.
- Study notes: pair this header with `kobil_open()` and `kobil_set_termios()` to see which protocol features are actually exercised.
