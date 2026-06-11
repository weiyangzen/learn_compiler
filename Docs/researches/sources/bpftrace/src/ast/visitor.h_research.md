# Research: sources/bpftrace/src/ast/visitor.h

Source group: `group-004691-b2c47bf976bb`
Grouped report: `Docs/researches/groups/group-004691-b2c47bf976bb_research.md`

## `sources/bpftrace/src/ast/visitor.h`
- Purpose: CRTP-based static visitor framework for the full AST, with generic handling for variants, vectors, optionals, and pointers.
- Important symbols: template `Visitor<Impl, R>`, per-node default `visit()` overloads, automatic dispatch helpers for `std::variant`, `std::vector`, `std::optional`, raw pointers.
- Dependencies: entire AST type graph plus `SizedType`.
- Integration role: base traversal mechanism used by many passes here (`TypeRuleCollector`, unstable-feature checker, USDT lifting).
- Risks:
  - Traversal order is encoded here and matters; `Program::visit()` comment explicitly notes ordering importance.
  - Mutation/replacement requires specialized overloads on dynamic wrapper types like `Expression`/`Statement`; otherwise visitors only traverse.
