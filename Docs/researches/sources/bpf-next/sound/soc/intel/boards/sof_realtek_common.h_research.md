# Research: sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.h

Source group: `group-004361-e6c79afffce2`
Grouped report: `Docs/researches/groups/group-004361-e6c79afffce2_research.md`

## `sources/bpf-next/sound/soc/intel/boards/sof_realtek_common.h`
- Purpose: Header exposing Realtek helper APIs and canonical DAI/device naming macros.
- Important symbols/config: Defines macros and APIs for RT1011, RT1015P, RT1015, RT1308, and RT1019P helpers.
- Dependencies/integration: Used by headset-codec board drivers and the amp-only `sof_ssp_amp` driver.
- Risks/study notes: `RT1015P` and `RT1019P` device-name macros intentionally omit `i2c-`, matching their auto-mode enumeration style.
