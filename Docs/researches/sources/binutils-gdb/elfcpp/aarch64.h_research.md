# Research: sources/binutils-gdb/elfcpp/aarch64.h

Source group: `group-000168-c278e6d0c953`
Grouped report: `Docs/researches/groups/group-000168-c278e6d0c953_research.md`

## `sources/binutils-gdb/elfcpp/aarch64.h`
- Purpose: ABI constants header for AArch64 ELF relocation codes within `elfcpp`.
- Important symbols/configuration: enum values `R_AARCH64_*` covering static relocations, TLS relocations, and dynamic relocations like `R_AARCH64_GLOB_DAT`, `R_AARCH64_RELATIVE`, `R_AARCH64_TLSDESC`.
- Dependencies: none beyond inclusion in C++ code that uses `namespace elfcpp`; comments reference the ARM AArch64 ELF ABI document and note a deliberate divergence for `TLS_DTPMOD64`/`TLS_DTPREL64` numbering.
- Integration role: shared numeric source of truth for linkers/loaders/object readers that need to interpret or emit AArch64 relocation records.
- Risks: ABI headers are compatibility-critical; the documented spec-vs-implementation mismatch for TLS relocations is easy to mishandle if another component trusts the spec instead of binutils practice.
- Study notes: focus on relocation families and the comment formulas (`S`, `A`, `P`, GOT/TLS terms). Those formulas explain linker semantics even though this file contains only constants.
