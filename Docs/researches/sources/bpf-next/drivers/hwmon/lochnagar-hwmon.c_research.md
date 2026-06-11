# Research: sources/bpf-next/drivers/hwmon/lochnagar-hwmon.c

Source group: `group-001888-169909cd8a37`
Grouped report: `Docs/researches/groups/group-001888-169909cd8a37_research.md`

## `sources/bpf-next/drivers/hwmon/lochnagar-hwmon.c`
- Purpose: platform hwmon driver for Cirrus Lochnagar2 boards, triggering on-demand current, voltage, temperature, and computed power measurements through the parent MFD regmap.
- Important symbols/configuration: `float_to_long()` converts device-returned IEEE754 values into integer hwmon units, `do_measurement()` sequences IMON control registers and polling, `request_data()` fetches the two-word result, and `power_nsamples[]` stores per-channel averaging depth for power reads.
- Integration role: this is not an I2C sensor driver; it is a `platform_driver` hanging off a parent Lochnagar MFD device. Probe obtains the parent `regmap`, seeds default power averaging to 96 samples, and registers channels with labels from `lochnagar_chan_names[]`.
- Dependencies: Lochnagar register definitions, `regmap_read_poll_timeout`, explicit sleeps/polls, and the hwmon read/write/string callback model. `read_power()` combines a voltage measurement with a current measurement; `SYSVDD` is treated specially with a hard-coded 5 V source.
- Risks: there is no caching, so every hwmon read can block on a fresh measurement cycle. Power averaging is only a software-side sample-count choice applied to the next measurement request. The `SYSVDD` hard-coded voltage means power for that rail is partly inferred, not measured.
- Study notes: understand the measurement protocol first (`CTRL1`..`CTRL4` sequence), then the unit conversions. The visible ABI is thin; most behavior lives in the sequencing and timing assumptions (`LN2_SAMPLE_US`, `LN2_MAX_NSAMPLE`).
