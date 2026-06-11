# Research: sources/bpf-next/drivers/hwmon/pmbus/stpddc60.c

Source group: `group-001895-546a1a2f191c`
Grouped report: `Docs/researches/groups/group-001895-546a1a2f191c_research.md`

## `sources/bpf-next/drivers/hwmon/pmbus/stpddc60.c`
- Purpose: PMBus driver for ST `STPDDC60`/`bmr481` that bridges a mixed VID/LINEAR encoding model and offset-based VOUT fault thresholds.
- Important symbols/config: `stpddc60_read_byte_data()` forces `PMBUS_VOUT_MODE` to a linear value; `stpddc60_read_word_data()` strips exponent bits from vendor VOUT registers; `stpddc60_write_word_data()` translates absolute limits into offset registers `STPDDC60_MFR_OV_LIMIT_OFFSET`/`_UV_LIMIT_OFFSET`.
- Dependencies/integration: Probe validates `PMBUS_MFR_MODEL`, installs custom callbacks into a shared static `stpddc60_info`, then calls `pmbus_do_probe()` and marks VOUT fault-limit sensors for runtime updates with `pmbus_set_update()`.
- Risks/study notes: The driver presents a cleaner linear view than the hardware natively uses. VOUT limit writes are lossy because hardware stores only coarse 50 mV offsets relative to commanded VID VOUT.
