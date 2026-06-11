# Research: sources/bpf-next/drivers/gpu/drm/msm/registers/rules-fd.xsd

Source group: `group-001727-59051c4729e3`
Grouped report: `Docs/researches/groups/group-001727-59051c4729e3_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/registers/rules-fd.xsd`
- Purpose: XML Schema defining the allowed structure for the Freedreno/Nouveau-style register database format.
- Important symbols/config: Declares top-level elements (`database`, `domain`, `array`, `reg32`, `bitset`, `enum`, etc.), attribute types like `HexOrNumber`, `Boolean`, `DomainWidth`, and grouping constructs for documentation, top-level objects, and register/array nesting.
- Dependencies/integration: Used by `gen_header.py` when `--validate` is enabled; XML files reference it through `xsi:schemaLocation`.
- Risks/study notes: The schema permits documentation-rich XML and several optional attributes, but generator support is narrower than schema capability in places; validation success does not guarantee generator semantic correctness.
