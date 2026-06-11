# Research: sources/bpf-next/drivers/iio/temperature/iqs620at-temp.c

Source group: `group-001962-83f562f2aaad`
Grouped report: `Docs/researches/groups/group-001962-83f562f2aaad_research.md`

## `sources/bpf-next/drivers/iio/temperature/iqs620at-temp.c`
- Purpose: small platform IIO front-end exposing the Azoteq IQS620AT temperature register through the parent IQS62x MFD/regmap.
- Important symbols/config: reads `IQS620_TEMP_UI_OUT`; constant scale is `1000`; offset depends on parent hardware generation (`IQS620_HW_NUM_V3` threshold changes offset from `-100` to `-40`).
- Dependencies/integration: depends on the parent `iqs62x_core` object and regmap supplied by the MFD; direct-mode only with one temperature channel.
- Risks/study notes: all hardware-specific knowledge is delegated to the parent core; the unit interpretation depends on fixed scale/offset constants, so any datasheet change would surface here quickly.
