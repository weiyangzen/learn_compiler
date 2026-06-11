# Research: sources/bpf-next/security/apparmor/include/match.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/match.h`
Purpose: DFA matcher definitions for AppArmor’s packed policy automata.

Important symbols/configuration: `struct aa_dfa`, table headers, table access macros, accept-flag helpers, matching entry points (`aa_dfa_match*`, `aa_dfa_leftmatch`, `aa_dfa_outofband_transition`), and on-disk/header constants like `YYTH_MAGIC`.

Dependencies/integration: file, capability, signal, label, and domain mediation all rely on these DFA operations.

Risks: table format is compact and endian-sensitive; accept-table flag semantics directly influence permission lookup, owner conditionals, and out-of-band transitions.

Study notes: out-of-band and NUL transitions are essential for paired rules and xattr/transition encodings.
