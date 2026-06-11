# Research: sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3400_thermal.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/intel/int340x_thermal/int3400_thermal.c`
- Purpose: master INT3400 ACPI participant driver exposing policy UUIDs, relationship tables, optional data vault/ODVP/prod-mode sysfs, and a synthetic thermal zone for DPTF coordination.
- Key symbols: UUID tables and `_OSC` negotiation (`int3400_thermal_run_osc()`, `set_os_uuid_mask()`); `evaluate_odvp()` materializes `odvpN` sysfs files from ACPI `ODVP`; `int3400_notify()` converts ACPI events into thermal uevents with a fake 20C temperature.
- Dependencies/integration: ACPI methods `IDSP`, `_OSC`, `GDDV`, `ODVP`, `IMOK`, `DCFG`; uses `acpi_parse_art/trt()`, misc-device registration, `thermal_tripless_zone_device_register()`, and sysfs/bin attributes.
- Risks/study notes: zone temperature is synthetic and only a notification carrier; many features are optional and failure-tolerant; ownership cleanup is intricate because sysfs groups, bin attrs, notify handlers, parsed tables, and ODVP arrays are all independent.
