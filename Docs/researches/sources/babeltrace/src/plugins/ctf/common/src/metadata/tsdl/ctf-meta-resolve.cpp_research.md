# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-resolve.cpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-resolve.cpp`
Implements the field-reference resolver for legacy CTF metadata: it converts sequence length and variant tag path strings into concrete `ctf_field_path` objects, validates ordering/scope rules, and stores resolved pointers/paths back into field classes. Key machinery includes `resolve_context`, the field-class stack helpers, absolute prefix tables for CTF scopes, `pathstr_to_field_path()`, `validate_target_field_path()`, and recursive `resolve_field_class()` / `ctf_trace_class_resolve_field_classes()`. Integration role is pre-translation normalization of dynamic references; risks are high because correctness depends on scope bookkeeping, relative-path lookup against original names, translated/untranslated state guards, and strict “target must precede source” constraints.
