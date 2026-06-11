# Research: sources/binutils-gdb/gprofng/src/Symbol.h

Source group: `group-000472-8c8043b32979`
Grouped report: `Docs/researches/groups/group-000472-8c8043b32979_research.md`

## `sources/binutils-gdb/gprofng/src/Symbol.h`
- Purpose: declares the lightweight address-range and symbol model used by the binary/debug reader stack.
- Important symbols/config: `Range` is half-open `[low, high)`; `Symbol` stores resolved function link (`func`), language, runtime value, save offset, image offset, aliasing, locality, flags, and definition state; `cardinal()` resolves aliases.
- Dependencies/integration: relies on external `Vector`, `Function`, `Module`, and language enums from broader gprofng headers; these objects are the common currency between ELF/stabs/DWARF readers and profiler functions.
- Risks/study notes: `cardinal()` hides alias indirection, so callers need to know whether they want the canonical symbol or the exact entry; fields are public and mutable, making invariants easy to violate.
