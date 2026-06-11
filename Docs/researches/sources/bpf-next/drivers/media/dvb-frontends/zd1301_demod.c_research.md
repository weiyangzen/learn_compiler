# Research: sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.c

Source group: `group-002128-f13df4ed3661`
Grouped report: `Docs/researches/groups/group-002128-f13df4ed3661_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/zd1301_demod.c`
- Purpose: platform-driver-based DVB-T demodulator for ZyDAS `ZD1301`, plus an embedded I2C master bridge for downstream tuner access.
- Important symbols: `struct zd1301_demod_dev`; module parameter `gain`; register access wrappers `zd1301_demod_wreg/rreg` call platform-data callbacks; exported accessors `zd1301_demod_get_dvb_frontend()` and `zd1301_demod_get_i2c_adapter()`.
- Core logic: `zd1301_demod_init()` and `zd1301_demod_sleep()` write fixed register sequences; `zd1301_demod_set_frontend()` requires tuner callbacks `set_params` and `get_if_frequency`, validates IF exactly `36.15 MHz`, maps bandwidth to register `0x6a50`, then writes a long tune sequence; `read_status()` treats `0x6a24` in `(0x01..0x1f)` as lock.
- I2C bridge: `zd1301_demod_i2c_master_xfer()` translates a narrow subset of Linux I2C transactions into demod register operations, supporting write, read, and write-then-read with small payloads.
- Dependencies: platform bus, board-supplied `zd1301_demod_platform_data`, DVB frontend core, Linux I2C adapter registration, jiffies/usleep polling.
- Integration role: creates both a DVB frontend and a child I2C bus, so a board can stack a tuner behind the demod.
- Risks: hardware assumptions are strict and under-abstracted (`if_frequency` must equal one literal value); I2C bridge supports only limited message shapes and sizes; tuning uses magic register sequences with little semantic naming; `dev->gain` can be mutated at runtime from a module parameter with no locking.
- Study notes: this driver is more of a platform shim around opaque register scripts than a fully modeled demodulator.
