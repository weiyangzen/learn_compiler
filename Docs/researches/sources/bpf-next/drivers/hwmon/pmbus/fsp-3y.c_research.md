# Research: sources/bpf-next/drivers/hwmon/pmbus/fsp-3y.c

Source group: `group-001893-86ec5fd56f37`
Grouped report: `Docs/researches/groups/group-001893-86ec5fd56f37_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/fsp-3y.c`
Purpose: PMBus driver for FSP/3Y PSUs with custom logical-to-physical page mapping and a required delay after page switches.

- Important symbols: `struct fsp3y_data`; `page_log_to_page_real()` maps Linux page indices to hardware page IDs; `set_page()` writes `PMBUS_PAGE` then sleeps 20–30 ms because the device lags page changes; `vout_linear_11` detects a noncompliant YH-5151E mode and injects/fixes `VOUT_MODE` and `READ_VOUT`.
- Dependencies: PMBus core, SMBus byte/word ops, delays.
- Integration role: probe auto-detects supported models from `PMBUS_MFR_MODEL`, snapshots current page, and then interposes page-handling on all later reads.
- Risks: page-switch latency is significant and impacts read performance; model support is intentionally limited to tested commands; correctness depends on hard-coded page maps and a fixed sleep window.
- Study notes: useful case where transport timing, not just register format, drives driver design.
