# Research: sources/bpf-next/include/soc/qcom/tcs.h

Source group: `group-003847-81d80cbe9517`
Grouped report: `Docs/researches/groups/group-003847-81d80cbe9517_research.md`

## `sources/bpf-next/include/soc/qcom/tcs.h`
- Purpose: core data structures and helper macros for Qualcomm TCS/RPMh command payloads.
- Important symbols: `MAX_RPMH_PAYLOAD`, `enum rpmh_state`, `struct tcs_cmd`, `struct tcs_request`, BCM-specific masks, and `BCM_TCS_CMD(...)`.
- Dependencies: `<linux/bitfield.h>` and `<linux/bits.h>` for `u32_encode_bits`, `BIT`, `GENMASK`.
- Integration role: shared command format between RPMh clients and the RPMh transport layer.
- Risks: comments clarify non-obvious `wait` semantics, especially the difference between per-command waiting and API-level sync/async behavior; misuse can produce unintended blocking or fire-and-forget writes.
- Study notes: the `addr` encoding packs slave ID and offset; that detail matters when correlating with Command DB addresses.
