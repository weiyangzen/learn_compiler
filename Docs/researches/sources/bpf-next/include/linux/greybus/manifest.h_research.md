# Research: sources/bpf-next/include/linux/greybus/manifest.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/manifest.h`
- Purpose: public entry point for parsing a Greybus manifest blob into interface state.
- Important symbols/config: single API `gb_manifest_parse(struct gb_interface *intf, void *data, size_t size)`.
- Dependencies/integration: consumes manifest wire data from control operations and populates interface-owned manifest/bundle structures.
- Risks: parser behavior and validation rules are not visible here; callers depend on correct size/data pairing.
- Study notes: intentionally thin header, with most semantics pushed into implementation and the manifest wire header.
