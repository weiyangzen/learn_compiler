# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DIG.h

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_DIG.h`
DIG/NHM/adaptivity header. It defines `struct dig_t`, `struct false_ALARM_STATISTICS`, DIG thresholds/bounds, and prototypes for DIG, FA, NHM, adaptivity, and CCK-CCA helpers. Integration role: data contract for `odm_DIG.c` and users in ODM core/watchdog paths. Study note: most runtime policy in `odm_DIG.c` is parameterized by these compile-time constants.
