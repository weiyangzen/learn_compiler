# Research: sources/bpf-next/sound/soc/sdca/sdca_functions.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/sdca_functions.c`
- Purpose: Main DisCo parser for SDCA functions, translating ACPI/fwnode properties into `sdca_function_data`, entities, controls, routes, clusters, init tables, filesets, and helper lookup functions.
- Key symbols: `sdca_lookup_functions()` discovers function descriptors; `sdca_parse_function()` drives full parsing; `find_sdca_entity_*()` families parse specialized entity metadata; `find_sdca_control_*()` derive labels, widths, datatypes, ranges, defaults, reset values, and volatility; exported lookup helpers (`sdca_selector_find_control()`, `sdca_id_find_cluster()`, etc.) underpin later layers.
- Dependencies/integration: consumes ACPI/fwnode DisCo data plus platform quirks from `sdca_device.c`, optionally adds HID devices through `sdca_hid.c`, and feeds the entire rest of the SDCA stack.
- Risks/study notes: this file is schema-heavy and correctness depends on property names, shape, and endian decoding; function-type patching preserves compatibility with pre-0x0801 SDCA revisions unless a quirk disables it; label-based entity resolution is used for some connections, so ambiguous prefixes are a potential subtlety.
