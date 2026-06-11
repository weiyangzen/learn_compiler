# Research: sources/bpf-next/net/atm/atm_misc.c

Source group: `group-004025-3a2e0dc39bef`
Grouped report: `Docs/researches/groups/group-004025-3a2e0dc39bef_research.md`

## `sources/bpf-next/net/atm/atm_misc.c`
Purpose: shared ATM utility functions for memory accounting, PCR goal selection, and SONET statistics copying/subtraction.

Important symbols/configuration:
- `atm_charge` / `atm_alloc_charge` manage receive memory accounting against `sk_rmem_alloc` and `sk_rcvbuf`.
- `atm_pcr_goal` encodes policy for choosing effective PCR from traffic parameters.
- `sonet_copy_stats` / `sonet_subtract_stats` translate atomic kernel stats to/from exported structures.

Dependencies/integration:
- Used by ATM drivers and core; all shown helpers are exported symbols.

Risks:
- `atm_alloc_charge` precharges based on `SKB_TRUESIZE(pdu_size)` then adjusts after allocation; callers rely on this accounting discipline.
- `atm_pcr_goal` returns signed values with overloaded semantics (positive = round up from min, negative = round down from pcr/max, zero = use maximum), so misuse is easy if callers ignore contract comments.

Study notes:
- Read the `atm_pcr_goal` comment closely; it is the main behavioral content in this file.
