# Research: sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.h

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/examples/kabi_ex.h`
- Purpose: example/test corpus for `gendwarfksyms --stable`, with embedded `FileCheck` expectations documenting intended serialized type output and version-expansion behavior.
- Important coverage: declaration-only treatment, enum member ignore/value override, reserved-field reuse, reserved arrays, ignored alignment-hole fields, field replacement, byte-size override, type-string override, and symbol-level type-string override.
- Dependencies/integration: relies on `kabi.h` macros and comments describing how to compile and validate with `FileCheck`. It doubles as documentation for the stable mode contract.
- Risks/study notes: the comments are the actual spec here. The examples make explicit that some features are safe only under narrow ABI assumptions; the tool preserves versions, but correctness remains the user’s responsibility.
