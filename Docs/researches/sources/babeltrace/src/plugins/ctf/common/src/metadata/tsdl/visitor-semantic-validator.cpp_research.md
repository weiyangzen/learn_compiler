# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-semantic-validator.cpp

Source group: `group-000032-f52681b60ed6`
Grouped report: `Docs/researches/groups/group-000032-f52681b60ed6_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/tsdl/visitor-semantic-validator.cpp`

Purpose: performs AST-level semantic validation after parent links exist, rejecting structurally valid parses that are not allowed by TSDL/CTF semantics as implemented here.

Important symbols/configuration:
- Entry point: `ctf_visitor_semantic_check()`.
- Recursive engine: `_ctf_visitor_semantic_check()`.
- Focused rule helpers: `ctf_visitor_unary_expression()`, `ctf_visitor_field_class_specifier_list()`, `ctf_visitor_field_class_specifier()`, `ctf_visitor_field_class_declarator()`.
- Distinguishes structural incoherence (`-EINVAL`) from forbidden-but-recognized constructs (`-EPERM`).

Dependencies:
- Requires `ctf_visitor_parent_links()` from the sibling visitor.
- Uses AST node enums/layouts from `ast.hpp` and list traversal utilities.
- Logging attaches line numbers and parent/child node types to failures.

Integration role:
- Acts as a gate between raw parse tree and IR generation.
- Encodes policy constraints that IR generation assumes, such as:
  - left side of CTF expressions must be strings,
  - `.`/`->` links only within CTF expressions,
  - enumerator ranges must be one value or `start ... end`,
  - alias declarators are tightly restricted,
  - abstract arrays are forbidden for alias targets.

Risks:
- Like parent-links, it uses `node->visited` to skip already-visited nodes, so repeated validations depend on external visited-state handling.
- Validation is distributed across many parent-type switches; AST evolution requires synchronized updates or valid new constructs will be rejected as “incoherent”.
- The validator intentionally encodes implementation limits, not just grammar rules; for example alias restrictions and nested-unary-expression bans may be stricter than a broader grammar permits.

Study notes:
- This file explains many “why” constraints later mirrored by `visitor-generate-ir.cpp` error paths.
- The alias-related rules in `ctf_visitor_field_class_declarator()` are especially important for understanding why IR generation can treat alias identifiers as normalized strings.
