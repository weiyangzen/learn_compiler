# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-parent-links.cpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-parent-links.cpp`

Purpose: walks the AST and assigns each child node’s `parent` pointer, establishing upward navigation required by later semantic validation.

Important symbols/configuration:
- `ctf_visitor_parent_links()` is the recursive dispatcher over all supported `NODE_*` kinds.
- `ctf_visitor_unary_expression()`, `ctf_visitor_type_specifier()`, and `ctf_visitor_field_class_declarator()` handle node-specific child wiring.
- Uses `node->visited` as an early-exit guard.

Dependencies:
- `ast.hpp` for node layouts and enums.
- `common/list.h` list traversal macros.
- Logging helpers for line-based error reporting.

Integration role:
- `ctf_visitor_semantic_check()` invokes this first, so semantic rules can inspect `node->parent`.
- Parent pointers are also useful for any later AST transformation/diagnostic code that needs context-sensitive checks.

Risks:
- In `ctf_visitor_field_class_declarator()`, the bitfield case sets `node->u.field_class_declarator.bitfield_len = node;` before recursing; that looks like an overwrite bug where `bitfield_len->parent = node` was probably intended.
- The function claims semantic validation “recreate[s]” parent links each time, but the `visited` short-circuit means that only works if visitation flags are cleared elsewhere.
- Coverage is explicit per node type; adding new AST node variants requires updating this visitor or parent links silently stop being complete.

Study notes:
- This file is small but foundational: semantic errors later depend on parent/child coherence checks established here.
- Compare its traversal cases with the semantic validator’s switch to understand the AST shape the rest of the metadata pipeline expects.
