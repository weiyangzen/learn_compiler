# Research: sources/bpf-next/drivers/rtc/rtc-mcp795.c

Source group: `group-003145-739cfba8003d`
Grouped report: `Docs/researches/groups/group-003145-739cfba8003d_research.md`

## `sources/bpf-next/drivers/rtc/rtc-mcp795.c`
- Purpose: SPI RTC driver for Microchip MCP795 with time, alarm0, and wake IRQ support.
- Important symbols/configuration: custom SPI opcodes (`MCP795_READ/WRITE`), oscillator control via `ST`, `EXTOSC`, and `OSCON` bits, alarm enable/flag bits in `CONTROL`/`ALM0_DAY`, silicon workaround writing month/date separately.
- Dependencies/integration: SPI core, RTC core, optional DT compatible `"maxim,mcp795"` despite Microchip device naming, optional falling-edge IRQ.
- Risks/study notes: `set_time()` stops oscillator, preserves/restores `EXTOSC`, and uses two writes to avoid a documented date/month corruption issue; alarm API rejects past alarms and alarms >= roughly one year out; alarm interrupt is one-shot because handler disables alarm immediately.
