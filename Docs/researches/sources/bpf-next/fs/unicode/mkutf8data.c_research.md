# Research: sources/bpf-next/fs/unicode/mkutf8data.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/mkutf8data.c`
Purpose: Host-side generator for `utf8data.c`, producing compact trie tables for Unicode NFDI and NFDICF normalization plus self-verification.

Important symbols/configuration:
- Input files/defaults: `DerivedAge.txt`, `DerivedCombiningClass.txt`, `DerivedCoreProperties.txt`, `UnicodeData.txt`, `CaseFolding.txt`, `NormalizationCorrections.txt`, `NormalizationTest.txt`.
- Core data structures:
  - `struct unicode_data`: per-codepoint age/ccc/decomposition/casefold state.
  - `struct tree` / `struct node`: trie construction, pruning, indexing, emission metadata.
- Pipeline:
  - parse ages/ccc/decompositions/casefold/ignorables/corrections
  - algorithmically add Hangul decomposition
  - recursively expand decompositions (`nfdi_decompose`, `nfdicf_decompose`)
  - build per-version tries (`trees_init`, `trees_populate`, `trees_reduce`)
  - verify lookup correctness (`trees_verify`) and normalization behavior (`normalization_test`)
  - emit C source (`write_file`).
- Runtime-aligned concepts are duplicated here: trie node byte encoding, leaf format, cursor normalization algorithm.

Dependencies:
- Standard C library only; this is a host tool, not kernel runtime code.
- Output must match runtime expectations in `utf8-norm.c` / `utf8n.h`.

Integration role:
- Generates the ABI-like data tables consumed by the in-kernel normalization implementation.

Risks:
- Large global arrays (`unicode_data[0x110000]`, per-tree `leafindex[0x110000]`) make memory footprint significant during generation.
- Many parser paths assume UCD input format stability and use fixed small buffers / fixed decomposition array size `19`.
- The generator and runtime duplicate complex trie semantics; divergence would be hard to detect without tests.

Study notes:
- The file is effectively both compiler and oracle for the runtime table format.
- The most important parts to understand first are leaf encoding, trie emission, and `utf8byte()`’s canonical-combining-class scan model.
- `normalization_test()` only validates NFDI against `NormalizationTest.txt`; casefold behavior is verified structurally and later by KUnit.
