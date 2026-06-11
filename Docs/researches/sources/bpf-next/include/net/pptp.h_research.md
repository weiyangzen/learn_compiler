# Research: sources/bpf-next/include/net/pptp.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/pptp.h`
- Purpose: PPTP GRE framing definitions and a few helper constants/macros.
- Important symbols: PPP LCP echo constants, `WRAPPED` sequence helper macro, `struct pptp_gre_header`, `PPTP_HEADER_OVERHEAD`.
- Dependencies: GRE base header definitions and Linux integer types.
- Integration role: supports PPTP GRE encapsulation/decapsulation and sequence accounting.
- Risks/study notes: `WRAPPED` is a narrow heuristic for 24-bit window wrap detection; packed GRE header layout is wire-format sensitive.
