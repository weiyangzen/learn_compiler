# Research: sources/bpf-next/include/linux/acpi_amd_wbrf.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/acpi_amd_wbrf.h`
- Purpose: ACPI interface for AMD WiFi Band RFI/WBRF coordination between producers and consumers.
- Important symbols/configuration: `MAX_NUM_OF_WBRF_RANGES`, add/remove action codes, `struct freq_band_range`, `struct wbrf_ranges_in_out`, and notifier action `WBRF_CHANGED`; APIs report support, add/remove records, retrieve active bands, and register notifiers.
- Dependencies/integration: gated on `CONFIG_AMD_WBRF`; uses `struct device` and notifier chains.
- Risks: consumers must tolerate the stubbed `-ENODEV`/`false` path when the feature is not built; range arrays are fixed-size.
- Study notes: the header suggests a bidirectional model: producers submit exclusion ranges, consumers subscribe and fetch consolidated state.
