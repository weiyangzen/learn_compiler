# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/spi.h`
- Purpose: defines WSPI command and initialization bitfields for the wl1251 SPI transport.
- Important symbols/config: `WSPI_CMD_*` fields encode read/write commands; `WSPI_INIT_CMD_*` fields define the wake/init sequence; `HW_ACCESS_WSPI_FIXED_BUSY_LEN` derives from `WL1251_BUSY_WORD_LEN`.
- Dependencies/integration: consumed only by `spi.c`; also includes `cmd.h`, `acx.h`, and `reg.h` for shared constants.
- Risks/study notes: bus framing here is ABI-sensitive; the byte order and CRC behavior in `spi.c` depend directly on these macros.
