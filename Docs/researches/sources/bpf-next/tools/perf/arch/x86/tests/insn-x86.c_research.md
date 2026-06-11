# Research: sources/bpf-next/tools/perf/arch/x86/tests/insn-x86.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/insn-x86.c`
- Purpose: executes the generated x86 instruction-decoder regression test and verifies both raw decode length and Intel PT instruction classification.
- Important symbols: `struct test_data` defines each case (`data`, expected length/relocation, expected op/branch strings, disassembly text). `test_data_32[]` and `test_data_64[]` include generated fixtures and append a few manual cases (`rdpkru`, `wrpkru`, `erets`, `eretu`).
- Core logic: `get_op()` and `get_branch()` translate textual expectations into Intel PT enum values. `test_data_item()` runs `insn_decode()` and `intel_pt_get_insn()`, then compares length, op, branch, and relative target metadata. `test_data_set()` iterates a whole table.
- Dependencies: `asm/insn.h` for `insn_decode`, Intel PT decoder headers for `intel_pt_get_insn`, and generated include files `insn-x86-dat-32.c` / `insn-x86-dat-64.c`.
- Integration role: bridges the generated assembly corpus into perf’s automated test framework via `test__insn_x86()`. It validates that generic x86 decoding and Intel PT-specific categorization remain aligned.
- Risks: string-to-enum mapping must stay synchronized with Intel PT enum additions; unsupported names return `-1` and will fail tests. Because the main datasets are generated includes, stale generated files can make this test validate the wrong corpus even if this runner is unchanged.
- Study notes: the interesting behavior is in `test_data_item()`: decode once with the generic x86 decoder, then re-interpret with Intel PT metadata rules. The test is intentionally dual-purpose.
