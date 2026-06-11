## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`

Partial view of an AMDGPU DCN 4.1.0 ASIC register-offset header. It is a pure C preprocessor catalog: each hardware register gets a `reg...` offset macro plus a matching `reg..._BASE_IDX` macro. There are no functions, structs, includes, or runtime logic in the visible chunk.

Purpose: provide compile-time MMIO register identifiers for display-core programming. The visible address blocks cover DCCG/display clocks, DMU/DMCUB, RBBMIF, interrupt routing/status, display power gating, display writeback, MCIF writeback, MMHUBBUB/DCHUBBUB memory paths, Azalia/HDA audio, VM contexts, HUBP/HUBPREQ/HUBPRET, cursor and metadata registers.

Important symbols/configuration:
- Header guard: `_dcn_4_1_0_OFFSET_HEADER`.
- Clock/DCCG registers: `regDENTIST_DISPCLK_CNTL`, `regDPSTREAMCLK_CNTL`, `regDCCG_GATE_DISABLE_CNTL*`, `regDPPCLK*_DTO_PARAM`, `regOTG*_PIXEL_RATE_CNTL`, `regDP_DTO*_PHASE/MODULO`.
- DMCUB control and mailbox registers: `regDMCUB_REGION*_OFFSET`, `regDMCUB_INTERRUPT_*`, `regDMCUB_INBOX*`, `regDMCUB_OUTBOX*`, `regDMCUB_SCRATCH*`, `regDMCUB_GPINT_DATAIN*`.
- Interrupt routing/status: many `regDISP_INTERRUPT_STATUS_CONTINUE*` and `reg*_INTERRUPT_DEST` macros.
- Writeback and color pipeline registers: `regDWB_*`, including CRC, gamut remap, OGAM LUT/RAM A/B regions.
- Memory/VM path registers: `regDCHUBBUB_*`, `regDCN_VM_CONTEXT*_...`, `regDCN_VM_FAULT_*`, `regDCHUBBUB_SDPIF_*`.
- Plane fetch registers: `regHUBP0_*`, `regHUBPREQ0_*`, `regHUBPRET0_*`, repeated for `HUBP1/HUBPREQ1/HUBPRET1` in the visible tail.
- Audio registers: `regAZALIA_*`, `regAZF0STREAM*_*`, `regAZF0ENDPOINT*_*`, `regAZF0INPUTENDPOINT*_*`.

Dependencies and integration role: this header has no direct textual dependencies, but it is meant to be included by AMD display driver code that expands these register names through register-access tables/macros. The `_BASE_IDX` values distinguish register spaces; identical numeric offsets can appear under different base indices, e.g. `0x004a` is used with different `BASE_IDX` values, so consumers must combine both pieces correctly.

Risks:
- Visible typo-like macro: `regPHYPLLE_PIXCLK_RESYNC_CNTL_BASE_IDX` expands to `1 1`, not a single integer token. If compiled as shown and referenced in an expression, this would be invalid C.
- This is hardware/ABI-sensitive data. Changing any offset or base index can silently redirect MMIO accesses to the wrong register.
- The chunk ends mid-token at `#define regHUBPRET1_`, but that is a chunk boundary artifact unless the full file also truncates there.
- Generated register headers are hard to review manually; pattern breaks, duplicate names, or malformed macros are the main defects to scan for.

Study notes: read this as a map, not implementation logic. Group related blocks by `addressBlock` comments, then pair every `regX` with `regX_BASE_IDX`. For driver behavior, search consumers of specific register names rather than trying to infer semantics from offsets alone.
