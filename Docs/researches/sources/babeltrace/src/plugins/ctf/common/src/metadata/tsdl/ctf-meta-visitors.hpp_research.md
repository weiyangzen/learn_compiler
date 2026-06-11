# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-visitors.hpp

Source group: `group-000031-f5c828659767`
Grouped report: `Docs/researches/groups/group-000031-f5c828659767_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/ctf-meta-visitors.hpp`
Declares the metadata “visitor/pass” API over legacy `ctf_trace_class`, including resolve, translate, validation, semantic updates, alignment updates, and warnings. It centralizes pipeline entry points like `ctf_trace_class_resolve_field_classes()`, `ctf_trace_class_update_*()`, `ctf_trace_class_translate()`, and `ctf_trace_class_warn_meaningless_header_fields()`. Study note: this header reveals the processing model as a sequence of mutating passes over the same in-memory legacy IR.
