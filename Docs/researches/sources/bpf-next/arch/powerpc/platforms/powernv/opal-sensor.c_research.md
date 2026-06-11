# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-sensor.c`
- Purpose: provides exported helpers to synchronously read OPAL sensor values as 32-bit or 64-bit quantities and instantiates an `opal-sensor` platform device.
- Important symbols/config: `opal_get_sensor_data()`, `opal_get_sensor_data_u64()`, `opal_sensor_init()`, fallback from `OPAL_SENSOR_READ_U64` to 32-bit reads.
- Dependencies: OPAL sensor read APIs, async completion framework, DT `/ibm,opal/sensors`.
- Integration role: common kernel API for platform sensor drivers and platform-device setup entry point.
- Risks: async completion stores data through firmware-populated stack locals; `OPAL_WRONG_STATE` is mapped specially to `-EIO`, other statuses go through `opal_error_code()`.
- Study notes: 64-bit support is optional and gracefully downgraded.
