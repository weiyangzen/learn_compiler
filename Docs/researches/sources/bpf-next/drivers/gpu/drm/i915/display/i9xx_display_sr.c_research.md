# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.c

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.c`
- Purpose: save/restore of selected legacy display state across suspend/resume or similar restore paths for older i9xx-era display blocks.
- Important symbols/configuration: `i9xx_display_save_swf()`, `i9xx_display_restore_swf()`, `i9xx_display_sr_save()`, `i9xx_display_sr_restore()`, and saved fields in `display->restore` such as `saveSWF*`, `saveDSPARB`, `saveGCDGMBUS`.
- Dependencies: MMIO register access, PCI config space access (`GCDGMBUS`), display-version/platform checks, and scratch/arbitration register macros from included headers.
- Integration role: centralizes restoration of scratch firmware registers and display arbitration settings for old GMCH/display generations.
- Risks: logic is tightly keyed to `DISPLAY_VER()` and `mobile`/`HAS_GMCH()` distinctions; only a narrow subset of state is preserved here, so callers must handle the rest elsewhere.
- Study notes: the scratch-register loop bounds change by platform generation, which is the main thing to verify if this code is ever modified.
