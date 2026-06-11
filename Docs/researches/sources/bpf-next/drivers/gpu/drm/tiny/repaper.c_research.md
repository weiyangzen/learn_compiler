# Research: sources/bpf-next/drivers/gpu/drm/tiny/repaper.c

Source group: `group-001815-67cc0dbd726a`
Grouped report: `Docs/researches/groups/group-001815-67cc0dbd726a_research.md`

## `sources/bpf-next/drivers/gpu/drm/tiny/repaper.c`
- Purpose: DRM simple-kms driver for Pervasive Displays RePaper e-ink panels, implementing the vendor’s staged waveform update model with temperature-dependent timing.
- Important symbols/config: `struct repaper_epd` captures per-panel geometry, GPIOs, waveform staging state, channel-select tables, and cached `current_frame`. Core image transformation happens in `repaper_even_pixels()`, `repaper_odd_pixels()`, `repaper_all_pixels()`, and `repaper_one_line()`, which generate controller line buffers for stages `COMPENSATE`, `WHITE`, `INVERSE`, and `NORMAL`.
- Dependencies: SPI, multiple GPIO rails (`panel-on`, `border`, `discharge`, `reset`, `busy`), optional thermal zone, DRM simple display pipe shadow-plane helpers, mono conversion from XRGB8888, and model-specific mode/channel tables.
- Integration role: Probe selects behavior from DT/SPI model IDs, allocates line and current-frame buffers, builds a single fixed-mode connector+simple-pipe pipeline, and uses `repaper_fb_dirty()` to perform full-screen staged refreshes because partial updates are controller/state dependent.
- Risks/study notes: Update cost is high and temperature-sensitive; stage duration is multiplied using coarse thermal buckets. Partial mode only works after an initial clear/full update sequence. Several power-up delays are taken from userspace, and comments note datasheet mismatches. This file is the most waveform/state-machine-heavy of the group.
