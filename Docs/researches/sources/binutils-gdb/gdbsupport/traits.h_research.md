# Research: sources/binutils-gdb/gdbsupport/traits.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/traits.h`
Purpose: common metaprogramming helpers, especially the detection idiom and readable boolean trait combinators.

Key symbols: `nonesuch`; `is_detected`, `detected_t`, `detected_or_t`, `is_detected_exact`, `is_detected_convertible`; aliases `Not`, `Or`, `And`, `Requires`; `RequireLongest`.

Dependencies/integration: foundational utility used by many SFINAE-heavy headers like `poison.h`, `packed.h`, `scope-exit.h`.

Risks/study notes: this is “concepts-light” infrastructure for pre-C++20 style constraints; `RequireLongest` is a narrow convenience alias for `LONGEST`/`ULONGEST`.
