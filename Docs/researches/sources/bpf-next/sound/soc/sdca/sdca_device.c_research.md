# Research: sources/bpf-next/sound/soc/sdca/sdca_device.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_device.c`
- Purpose: Small device-level helper library for SDCA metadata and platform quirks.
- Key symbols: `sdca_lookup_interface_revision()` reads firmware property `mipi-sdw-sdca-interface-revision`; `sdca_lookup_swft()` fetches the ACPI `SWFT` table; `sdca_device_quirk_match()` dispatches to quirk predicates for RT712_VB detection and Dell-specific function-type patch suppression.
- Dependencies/integration: used before or during class probe/function parsing to seed `slave->sdca_data` and gate compatibility behavior in `sdca_functions.c`.
- Risks/study notes: quirk logic is platform-specific and keyed off DMI plus device IDs/interface revisions; missing revision leaves the field at zero, which upstream code treats as undefined/invalid.
