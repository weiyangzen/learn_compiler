# Research: sources/bpf-next/tools/net/ynl/pyynl/lib/nlspec.py

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/pyynl/lib/nlspec.py`
- Purpose: object model and resolver for YAML netlink specifications. It loads YAML, validates against schema, constructs enums/attrs/structs/sub-messages/operations/mcast groups, and resolves cross-references iteratively.
- Important symbols:
  - Base machinery: `SpecException`, `SpecElement`, `resolve()`, `add_unresolved()`.
  - Definitions: `SpecEnumSet` / `SpecEnumEntry`, `SpecStruct` / `SpecStructMember`.
  - Attribute modeling: `SpecAttr`, `SpecAttrSet`.
  - Polymorphism: `SpecSubMessage`, `SpecSubMessageFormat`.
  - Operations/family: `SpecOperation`, `SpecMcastGroup`, `SpecFamily`.
  - Operation ID assignment logic: `_dictify_ops_unified()` and `_dictify_ops_directional()`.
- Dependencies: `pyyaml` for loading, optional `jsonschema` imported lazily, standard `collections` and `importlib`.
- Integration role: foundational metadata layer consumed by the Python runtime (`YnlFamily`) and by spec-oriented tooling. It translates human YAML into ordered, code-friendly objects plus request/reply lookup tables.
- Risks:
  - Resolution uses repeated retries catching `KeyError`/`AttributeError`; cyclic or malformed references eventually raise the last exception, which may be accurate but not very user-friendly.
  - `SpecAttrSet` subset handling depends on the referenced parent set already existing in `family.attr_sets`; ordering works because of iterative resolution, but debugging failures could be subtle.
  - Directional op ID computation is dense and stateful; changes to spec semantics here would affect request/reply matching broadly.
- Study notes: `SpecFamily.resolve()` is the central pass. It first instantiates definitions and attr sets, then sub-messages, then operations, then derives lookup maps like `req_by_value`, `rsp_by_value`, `ops`, and `ntfs`. Understanding those maps is key to understanding `ynl.py`.
