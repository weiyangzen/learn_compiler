# Research: sources/bpf-next/drivers/hwmon/ibmaem.c

Source group: `group-001885-2bec64a69f0d`
Grouped report: `Docs/researches/groups/group-001885-2bec64a69f0d_research.md`

## `sources/bpf-next/drivers/hwmon/ibmaem.c`
- Purpose: IPMI-backed `hwmon` driver for IBM Active Energy Manager, exposing energy, derived power, temperatures, and AEM2 power-cap registers; it probes both AEM1 and AEM2 firmware instances behind each BMC.
- Important symbols/config: IPMI netfn/cmd set (`AEM_NETFN`, `AEM_FIND_FW_CMD`, `AEM_ELEMENT_CMD`, `AEM_FW_INSTANCE_CMD`); per-device state in `struct aem_data`; sensor templates in `aem1_ro_sensors`/`aem2_ro_sensors`; `power_period[]` controls the sleep window used by `aem_show_power()`.
- Dependencies/integration: integrates with the IPMI watcher API (`ipmi_smi_watcher_register`), creates one platform child and one hwmon device per discovered AEM instance, and publishes custom sysfs files via `device_create_file()`.
- Risks/study notes: `update_aem1_sensors()`/`update_aem2_sensors()` never set `last_updated` or `valid`, so refresh caching is effectively disabled; request paths do not check `aem_send_message()` return values; completions are initialized once but never visibly reinitialized before each transaction; sensor reads silently ignore per-read failures, so exported values may be stale or partial.
