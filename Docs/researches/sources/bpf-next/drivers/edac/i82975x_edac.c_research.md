# Research: sources/bpf-next/drivers/edac/i82975x_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/i82975x_edac.c`
- Purpose: Intel 82975X DDR2 EDAC driver using MCHBAR MMIO for row boundaries and extended error-address registers.
- Key symbols: `struct i82975x_error_info` adds `XEAP` for the high address bit and channel selection from `EAP`; `dual_channel_active()` infers symmetric dual-channel mode by comparing per-channel DRBs; `i82975x_init_csrows()` assigns DIMM labels and 128-byte grain.
- Dependencies/integration: PCI+EDAC polling driver; maps `MCHBAR`, checks ECC enable from `DRC_CHxM0`, and clears pending errors on startup.
- Risks/study notes: layer sizing in `edac_mc_alloc()` looks unusual for chip-select vs channel dimensions and is worth verifying against EDAC core expectations; static `i82975x_registered` changes removal behavior depending on fallback init; error address translation is more complex than older hub drivers because `XEAP` and `EAP[0]` participate.
