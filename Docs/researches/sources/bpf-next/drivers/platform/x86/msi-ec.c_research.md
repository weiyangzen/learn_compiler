# Research: sources/bpf-next/drivers/platform/x86/msi-ec.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/msi-ec.c`
- Purpose: Selects an MSI embedded-controller configuration based on firmware version and exposes battery charge thresholds through ACPI battery hooks.
- Important symbols: many `CONF*` tables, `CONFIGS[]`, `struct msi_ec_conf conf`, `load_configuration()`, threshold show/store helpers, `battery_hook`.
- Dependencies/integration: Depends on low-level EC read/write helpers from elsewhere, DMI only as a broad vendor hint, and the ACPI battery hook subsystem for sysfs exposure.
- Behavior details: Reads a fixed EC firmware-version string, matches it against hardcoded allowlists, copies the selected config into `conf`, then registers start/end charge-threshold attributes on batteries.
- Risks: Visible functionality here is limited, but the config table contains many “unknown” and “unsupported” sentinel addresses plus comments like “needs testing”; correctness is firmware-specific and incomplete by design. `MSI_EC_ADDR_UNKNOWN` and `MSI_EC_ADDR_UNSUPP` share the same value, so callers cannot distinguish them numerically.
- Study notes: Most of the file is configuration data, not control flow. The meaningful research target is how those structs encode per-model EC memory maps.
