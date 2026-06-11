# Research: sources/bpf-next/rust/helpers/helpers.c

Source group: `group-004161-499f9bde8fc7`
Grouped report: `Docs/researches/groups/group-004161-499f9bde8fc7_research.md`

## `sources/bpf-next/rust/helpers/helpers.c`
Purpose: Central aggregation unit for all Rust C helpers, controlling inline-vs-bindgen behavior and helper inclusion.

Important symbols/configuration: `__rust_helper` macro changes under `__BINDGEN__`; includes every helper `.c` fragment in alphabetical order.

Dependencies/integration: Compiled either as C object or LLVM bitcode depending on `CONFIG_RUST_INLINE_HELPERS`; also serves as bindgen input for helper symbol generation.

Risks: Translation-unit aggregation means compile failures or macro interactions here affect the entire helper surface. Inline behavior differences can change symbol-export and inlining outcomes.

Study notes: This is the hub of the helper architecture. The `__rust_helper` comment explains why helpers are force-inlined in normal builds.
