# Research: sources/bpf-next/tools/lib/python/abi/abi_parser.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/abi/abi_parser.py`
Core ABI-document parser that walks `Documentation/ABI`, tokenizes tagged sections (`What`, `Description`, etc.), builds symbol/file reference tables, emits enriched text/ReST, and supports duplicate checks plus regex search. Important integration points are `AbiDebug`, `ABI_DIR`, file walking, per-file parser state stored on a `Namespace`, and cross-reference generation into docs; main risks are parser permissiveness around malformed tags/indentation, key collision handling via seeded suffixes, and the heavy reliance on regex/state-machine behavior for ABI doc correctness.
