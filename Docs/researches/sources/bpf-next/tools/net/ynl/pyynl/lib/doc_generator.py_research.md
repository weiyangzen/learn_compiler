# Research: sources/bpf-next/tools/net/ynl/pyynl/lib/doc_generator.py

Source group: `group-004432-76b9b3f8a70a`
Grouped report: `Docs/researches/groups/group-004432-76b9b3f8a70a_research.md`

## `sources/bpf-next/tools/net/ynl/pyynl/lib/doc_generator.py`
- Purpose: converts YAML netlink specs into RST documentation, adding source line annotations to make generated docs traceable back to YAML.
- Important symbols:
  - `NumberedSafeLoader` injects `__lineno__` into parsed mappings.
  - `RstFormatters` centralizes formatting primitives for sections, labels, fields, bullets, refs, and titles.
  - `YnlDocGenerator` provides structured parsers: `parse_operations()`, `parse_definitions()`, `parse_attr_sets()`, `parse_sub_messages()`, `parse_yaml()`, `parse_yaml_file()`.
- Dependencies: uses `yaml.SafeLoader`; references schema concepts by convention only, not by `SpecFamily`.
- Integration role: standalone documentation pipeline for YAML specs, parallel to but separate from the live spec/runtime parser.
- Risks:
  - Assumes many fields exist in expected shapes (`operation["doc"]`, `entry["attributes"]`, etc.); malformed but loadable YAML will fail with raw `KeyError`.
  - `parse_do()` iterates dict keys in source order and emits most values as plain strings, so richer nested structures outside known keys are only lightly handled.
- Study notes: unlike `nlspec.py`, this module works directly on raw YAML dict/list structures. The added `.. LINENO` comments are the main implementation-specific feature worth remembering.
