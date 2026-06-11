# Research: sources/bpf-next/drivers/greybus/manifest.c

Source group: `group-001851-ff76e64382f1`
Grouped report: `Docs/researches/groups/group-001851-ff76e64382f1_research.md`

## `sources/bpf-next/drivers/greybus/manifest.c`
- Purpose: parses interface manifests into temporary descriptor records, resolves strings, creates bundles, and attaches CPort descriptors.
- Important symbols/config: `struct manifest_desc`; `identify_descriptor()`; `gb_string_get()`; `gb_manifest_parse_cports()`, `gb_manifest_parse_bundles()`, `gb_manifest_parse_interface()`, `gb_manifest_parse()`.
- Dependencies: Greybus manifest/descriptor structs, `intf->manifest_descs`, `gb_bundle_create()/destroy()`.
- Integration role: called from `gb_interface_enable()` after fetching the manifest over the control connection; it is the source of bundle/cport topology.
- Risks: parsing is strict and rejects malformed sizes/types early; exactly one interface descriptor is required; unknown descriptor types hard-fail rather than being skipped; invalid bundle/cport groups are often dropped bundle-by-bundle, so interfaces can partially enumerate.
- Study notes: descriptors are first indexed into a linked list, then consumed destructively as strings/interface/bundles are processed; leftover descriptors only produce an informational “excess descriptors” message.
