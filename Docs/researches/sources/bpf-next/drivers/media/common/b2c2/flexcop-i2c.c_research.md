# Research: sources/bpf-next/drivers/media/common/b2c2/flexcop-i2c.c

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/b2c2/flexcop-i2c.c`
- Purpose: implements FlexCop’s internal 2-wire/I2C engine and exposes three Linux `i2c_adapter`s for demod, EEPROM, and tuner paths.
- Important symbols: `flexcop_i2c_request()` is the exported chunked read/write primitive; `flexcop_master_xfer()` adapts Linux `i2c_msg` sequences onto that primitive; `flexcop_i2c_operation()` polls `tw_sm_c_100` until `st_done` or ACK failure.
- Dependencies: uses FlexCop register unions (`tw_sm_c_100`, `tw_sm_c_104`), Linux I2C core, `fc->i2c_mutex`, and the per-port `struct flexcop_i2c_adapter`.
- Integration role: `flexcop_i2c_init()` registers three buses used later by frontend, tuner, and EEPROM code; `flexcop.c` initializes I2C before reading EEPROM MAC data.
- Risks: transfer size is hard-limited to 4 bytes per transaction and larger requests are split; probe-style 0/1-byte reads are faked as success for compatibility; `no_base_addr` and `FC_SKY_REV27` hacks encode board-specific protocol quirks; all errors collapse to `-EREMOTEIO`, so diagnostics are mostly debug-log driven.
- Study notes: the hardware encodes `total_bytes` as `len - 1`; writes preload `tw_sm_c_104` before kicking `tw_sm_c_100`; combined write-then-read Linux I2C transactions are recognized by adjacent message pairing.
