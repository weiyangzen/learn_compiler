# Research: sources/bpftrace/tests/field_analyser.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/field_analyser.cpp`
- Purpose: validates field/type discovery pass behavior using mock BTF data and optional real DWARF user info.
- Key symbols: pass pipeline runs parse, attachpoint parse, probe/AP expansion, args resolver, and `CreateFieldAnalyserPass()`; tests inspect imported structs, arrays, anon structs, bitfields, pointer dereference behavior, and struct casts from BTF and DWARF.
- Integration/risk/study notes: this is another ABI-heavy suite, especially for offsets, array flattening, anonymous record naming, and bitfield extraction. Important known limitation is disabled multidimensional-array precision under BTF flattening.
