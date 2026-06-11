# Research: sources/bpf-next/drivers/platform/x86/acerhdf.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/acerhdf.c`
- Purpose: legacy Acer/Gateway/Packard Bell thermal/fan platform driver; reads EC temperature registers and optionally takes fan control away from BIOS through the thermal framework.
- Key symbols/config: `bios_tbl[]` maps DMI vendor/product/BIOS prefixes to EC register layout and fan commands; module params `kernelmode`, `fanon`, `fanoff`, `interval`, `force_bios`, `force_product`; `trips[]` exposes one active trip plus a critical trip and forces `bang_bang` governor via `acerhdf_zone_params`.
- Dependencies/integration: uses DMI matching, ACPI EC `ec_read/ec_write`, a synthetic `platform_device`, `thermal_zone_device_register_with_trips()`, and a `thermal_cooling_device` named `acerhdf-fan`; init path is `check_hardware -> register_platform -> register_thermal`.
- Risks/study notes: hardware support is table-driven and aborts on unknown BIOS strings; manual EC writes are model-specific and potentially fragile; `acerhdf_check_param()` is called from custom `interval` param setter and mutates global trip thresholds at runtime; thermal registration error paths return `-EINVAL` on `IS_ERR()` without preserving the original PTR error.
