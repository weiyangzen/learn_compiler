# Research: sources/bpf-next/drivers/iio/dac/dpot-dac.c

Source group: `group-001943-c07956f8ce6a`
Grouped report: `Docs/researches/groups/group-001943-c07956f8ce6a_research.md`

## `sources/bpf-next/drivers/iio/dac/dpot-dac.c`
- Purpose: emulates a DAC by driving a digital potentiometer used as a divider on a `vref` regulator.
- Important symbols/config: `struct dpot_dac`, single output channel with RAW and SCALE, `dpot_dac_channel_max_ohms()` derives full resistance from the consumer IIO channel’s max raw plus scale format.
- Dependencies/integration/risk: depends on IIO consumer APIs and regulator APIs; requires the consumed channel to be `IIO_RESISTANCE`. Scale computation branches on `IIO_VAL_INT`, `IIO_VAL_FRACTIONAL`, and `IIO_VAL_FRACTIONAL_LOG2`, so odd dpot providers with other scale encodings are rejected.
