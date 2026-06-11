# Research: sources/bpf-next/drivers/media/platform/ti/vpe/sc_coeff.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/sc_coeff.h`
Purpose: static polyphase coefficient ROM for the scaler helper, plus enums naming ratio buckets.

Important symbols/configuration: horizontal ratio enums `HS_*`, vertical ratio enums `VS_*`, and two large `static const u16` arrays: `scaler_hs_coeffs` and `scaler_vs_coeffs`. The tables are organized as phase-major luma/chroma coefficient sets sized from `SC_NUM_PHASES`, `SC_H_NUM_TAPS`, and `SC_V_NUM_TAPS`.

Dependencies: `SC_*` constants from `sc.h`.

Integration role: data backbone for `sc_set_hs_coeffs()` and `sc_set_vs_coeffs()`. The library does not derive coefficients dynamically; it only chooses among these precomputed banks.

Risks: the tables are huge, opaque, and indexed indirectly, so accidental enum/table-order mismatch would be catastrophic and hard to spot. Because the arrays are `static` in a header, every translation unit that includes this file gets a private copy; that is acceptable here because only `sc.c` appears to include it, but wider inclusion would bloat `.rodata`.

Study notes: treat this as hardware tuning data. The key thing to learn is the indexing scheme, not the individual values.
