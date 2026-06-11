# Research: sources/bpf-next/drivers/platform/x86/amd/pmf/acpi.c

Source group: `group-003079-ce21db3eafdb`
Grouped report: `Docs/researches/groups/group-003079-ce21db3eafdb_research.md`

## `sources/bpf-next/drivers/platform/x86/amd/pmf/acpi.c`
- Purpose: ACPI method wrapper layer for APMF/APTS calls, interface discovery, notification handling, heartbeat logic, and Smart PC BIOS-input event capture.
- Key symbols/config: `apmf_if_call()` and `apts_if_call()` evaluate ACPI methods; `apmf_if_verify_interface()` caches supported functions/version/notifications; handlers `apmf_event_handler`, `_v1`, `_v2` process SBIOS requests and custom BIOS inputs into a ring buffer.
- Dependencies/integration: called from PMF core during init/deinit; relies on `supported_func` gating before feature use; interacts with Smart PC through `amd_pmf_invoke_cmd_enact()`, Auto Mode/CnQF through SBIOS request structs, and heartbeat delivery through delayed work or v2 event calls.
- Risks/study notes: object-shape validation is careful but still assumes packed ACPI buffers begin with a size field; v1/v2 notification handling differs materially; there are multiple mutex domains (`update_mutex`, `cb_mutex`, `cbi_mutex`) to separate policy updates from BIOS-input buffering.
