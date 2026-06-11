# Research: sources/bpf-next/drivers/platform/x86/amd/wbrf.c

Source group: `group-003080-01b4349b2339`
Grouped report: `Docs/researches/groups/group-003080-01b4349b2339_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/wbrf.c`
- Purpose: exposes AMD ACPI WBRF (“Wifi Frequency Band Manage”) producer/consumer APIs so one device can publish active RF ranges and other drivers can react.
- Important symbols: DSM function IDs `WBRF_RECORD` / `WBRF_RETRIEVE`; packed output struct `amd_wbrf_ranges_out`; producer API `acpi_amd_wbrf_add_remove()`; consumer API `amd_wbrf_retrieve_freq_band()`; notifier registration APIs.
- Dependencies: ACPI companion devices, `_DSM` evaluation, GUID `wifi_acpi_dsm_guid`, and the kernel blocking notifier framework.
- Integration role: acts as a small ACPI service layer shared by other drivers. Producers write active frequency bands into firmware; consumers register for `WBRF_CHANGED` and retrieve the current merged list.
- Risks: `amd_wbrf_retrieve_freq_band()` assumes the returned ACPI object is a buffer and does not visibly check `obj->type` before reading `obj->buffer`; only total buffer size is validated, not whether `num_of_ranges` itself exceeds the destination capacity; malformed firmware responses could therefore confuse consumers.
- Study notes: `wbrf_record()` carefully rebuilds the package based on nonzero ranges and rejects mismatches between `num_of_ranges` and actual populated entries. Notifications do not carry payload; consumers must re-read state.
