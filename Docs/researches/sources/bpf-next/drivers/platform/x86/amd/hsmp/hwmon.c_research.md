# Research: sources/bpf-next/drivers/platform/x86/amd/hsmp/hwmon.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/hsmp/hwmon.c`
- Purpose: optional hwmon facade over HSMP socket power telemetry and power-cap control.
- Key symbols/config: only `hwmon_power_*` attributes are implemented; writes send `HSMP_SET_SOCKET_POWER_LIMIT`, reads use `HSMP_GET_SOCKET_POWER*`; values are converted between HSMP mW and hwmon uW via `MICROWATT_PER_MILLIWATT`.
- Dependencies/integration: registered from frontend init through `hsmp_create_sensor()`, with socket index passed via `dev_set_drvdata()` payload.
- Risks/study notes: only one sensor class is exposed; write support is limited to power cap; typo `hsmp_hwmon_is_visble` is cosmetic.
