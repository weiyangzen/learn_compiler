# Research: sources/bpf-next/fs/unicode/utf8-norm.c

Source group: `group-003681-2fdc2d5d398c`
Grouped report: `Docs/researches/groups/group-003681-2fdc2d5d398c_research.md`

## `sources/bpf-next/fs/unicode/utf8-norm.c`
Purpose: Runtime trie walker and streaming normalizer for UTF-8 NFDI/NFDICF.

Important symbols/configuration:
- `utf8version_is_supported()` checks requested Unicode age against the loaded table.
- Local trie/leaf format mirrors the generator’s encoding.
- `utf8nlookup()` walks the compact trie for a codepoint, validates UTF-8, and synthesizes Hangul decomposition leaves algorithmically.
- `utf8nlen()` computes normalized length without materializing output.
- `utf8ncursor()` initializes a streaming normalization cursor.
- `utf8byte()` is the core iterator:
  - validates UTF-8
  - expands decompositions
  - handles “too new” characters by treating them as CCC 0
  - performs canonical combining-class ordering through repeated scans.

Dependencies:
- `struct unicode_map`, `struct utf8data_table`, and exported declarations from `utf8n.h`.
- Generated `utf8_data_table` layout must match the encoding assumed here.

Integration role:
- This is the algorithmic engine behind all public APIs in `utf8-core.c`.

Risks:
- Generator/runtime format coupling is strict; any encoding mismatch breaks lookup silently or catastrophically.
- Canonical ordering is implemented by repeated rescans, which is simple and streaming-friendly but subtle to reason about.
- Hangul handling is special-cased and must stay consistent with generator-side placeholder semantics.

Study notes:
- The two most important routines are `utf8nlookup()` and `utf8byte()`.
- The runtime only knows about bytes/leaf metadata; higher-level semantics like comparison and hashing are layered in `utf8-core.c`.
- Some helpers are exported only when KUnit is modular, which shows the intended test seam.
