# Research: sources/bcc/src/cc/frontends/clang/b_frontend_action.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/frontends/clang/b_frontend_action.h`
Purpose: declares the frontend rewrite classes and the shared state they operate on. Important symbols are `MapVisitor`, `BTypeVisitor`, `ProbeVisitor`, `BTypeConsumer`, and `BFrontendAction`, plus APIs exposing `rewriter()`, `table_storage()`, `maps_ns()`, fake-fd allocation, and rewritten-function bookkeeping. Dependencies are Clang AST/Frontend/Rewriter headers and `table_storage.h`. Integration role: this header defines the contract used by `loader.cc` to run the BCC rewrite pass and by the implementation file to coordinate multi-pass analysis. Risk: much of the behavior is encoded by shared mutable sets and rewrite state, so interface changes ripple widely.
