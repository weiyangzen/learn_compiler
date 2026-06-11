# Research: sources/bpf-next/net/bluetooth/eir.c

Source group: `group-004030-bdfc26e042e1`
Grouped report: `Docs/researches/groups/group-004030-bdfc26e042e1_research.md`

## `sources/bpf-next/net/bluetooth/eir.c`
- Purpose: Builds and parses Bluetooth EIR/AD payloads for inquiry, advertising, scan response, and periodic advertising data.
- Important symbols: `eir_create`, `eir_create_adv_data`, `eir_create_scan_rsp`, `eir_create_per_adv_data`, `eir_append_local_name`, `eir_append_appearance`, `eir_append_service_data`, `eir_get_service_data`.
- Dependencies: `struct hci_dev`, UUID list on the device, MGMT advertising flags, helper inline builders/parsers from `eir.h`.
- Integration role: Centralizes encoding policy for names, appearance, tx power, device ID, UUID lists, and instance-specific advertising payload composition.
- Risks: Space management is manual; callers must provide adequate buffers and sizes. UUID list generation truncates by downgrading “all” to “some” when space runs out. Behavior differs between legacy/global and per-instance advertising paths.
- Study notes: `eir_create_adv_data()` avoids duplicating the Flags AD field if instance data already includes one. `eir_get_service_data()` iterates over all service-data fields of a specific UUID, not just the first AD match.
