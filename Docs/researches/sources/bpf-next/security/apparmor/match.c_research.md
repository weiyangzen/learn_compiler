# Research: sources/bpf-next/security/apparmor/match.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/match.c`
- Purpose: DFA unpacking, verification, traversal, and left-match support for AppArmor’s serialized automata format.
- Important symbols: `aa_dfa_unpack`, `verify_table_headers`, `verify_dfa`, `aa_dfa_match`, `aa_dfa_match_len`, `aa_dfa_next`, `aa_dfa_match_until`, `aa_dfa_matchn_until`, `aa_dfa_leftmatch`.
- Binary/tooling relevance: consumes serialized DFA blobs with `table_set_header`/`table_header` records, validates magic/flags/table types, remaps 16-bit tables to 32-bit internal form, and supports optional equivalence classes plus diff-encoded/OOB transitions.
- Dependencies: low-level layout/macros from `include/match.h` plus generic helpers from `lib.h`; callers include policy loading, mount/network/file rule matching, and bootstrapped embedded DFAs.
- Integration role: this is the execution engine under most rule mediation. Other files assume DFA states index permission tables or accept metadata prepared during policy load/compat conversion.
- Risks: format validation is critical; malformed tables can otherwise create out-of-bounds transitions or diff-encoding loops. The unpacker mixes `kzalloc`/`kvzalloc`/`kvfree`, so ownership boundaries matter.
- Study notes: separate the pipeline into `unpack -> verify headers -> optional verify states -> runtime match`. The `match_char` macro is the central transition primitive used by all runtime traversals.
