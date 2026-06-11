# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.c

Source group: `group-001436-4fe50d979532`
Grouped report: `Docs/researches/groups/group-001436-4fe50d979532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_fixed_vs_pe_retimer.c`
- Purpose: vendor-specific 8b/10b training flow for a special retimer that requires fixed VS/PE interception and private sideband commands.
- Key symbols: `dp_fixed_vs_pe_read_lane_adjust()`, `dp_fixed_vs_pe_set_retimer_lane_settings()`, `dp_perform_fixed_vs_pe_training_sequence()`, plus the internal non-transparent variant. Numerous hard-coded vendor command byte sequences drive the retimer.
- Dependencies: reuses standard 8b/10b CR/EQ helpers for some paths, but also talks directly to the retimer through `link_configure_fixed_vs_pe_retimer()` / `link_query_fixed_vs_pe_retimer()` from `link_ddc.h`.
- Integration/risk/study notes: this is intentionally isolated because the protocol is non-standard. Risks are high: magic register writes, link-rate toggle workarounds, OUI-dependent behavior, and timing-sensitive retries. It is a good example of AMD DC encapsulating board-specific interop hacks outside the normal DP training file.
