# Research: sources/bpf-next/drivers/net/ipa/ipa_sysfs.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_sysfs.c`
- Exposes lightweight sysfs introspection for IPA version, offload flavor, and selected endpoint IDs.
- Important symbols: `ipa_version_string()`/`ipa_offload_string()` map internal version to user-visible strings; `ipa_endpoint_id_is_visible()` hides endpoint-ID attributes unless the endpoint is defined; four `attribute_group`s are exported for main driver registration.
- Study notes: offload reporting is simplified to `MAPv4` vs `MAPv5` based only on `IPA_VERSION_4_5`; endpoint attributes are backed by `ipa->name_map`, so they are only meaningful after endpoint init.
