# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.h

Source group: `group-001728-e6337461de2d`
Grouped report: `Docs/researches/groups/group-001728-e6337461de2d_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.h`
- Purpose: Inline MMIO helpers/macros for NV04 display blocks and declarations for the state-management routines in `hw.c`.
- Important symbols/configuration: Bitfield macros `MASK()` and `XLATE()`, inline accessors for PCRTC/PRAMDAC/PRMVIO/PRMCIO, TMDS helper accessors `nv_read_tmds()`/`nv_write_tmds()`, palette/VGA locking helpers, cursor and pitch helpers.
- Dependencies/integration: Consumed across DFP, TV, overlay, and CRTC code; bridges high-level display logic to raw register programming using `nvif`.
- Risks: Many helpers silently embed generation-specific behavior, especially `NVReadPRMVIO`/`NVWritePRMVIO` owner semantics and cursor/fb alignment quirks. Misusing these in new code can address the wrong head/register bank.
- Study notes: Treat this as the display MMIO vocabulary. Understanding `NVSetOwner`, CRTC lock helpers, and TMDS/VGA access patterns is prerequisite for reading the rest of `dispnv04`.
