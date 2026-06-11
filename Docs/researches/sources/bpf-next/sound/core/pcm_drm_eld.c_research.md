# Research: sources/bpf-next/sound/core/pcm_drm_eld.c

Source group: `group-004208-9e7f33201e0f`
Grouped report: `Docs/researches/groups/group-004208-9e7f33201e0f_research.md`

## `sources/bpf-next/sound/core/pcm_drm_eld.c`
- Purpose: HDMI/DisplayPort ELD parsing and ALSA hw-constraint helpers that limit PCM rates/channels based on sink-reported capabilities, plus debug/proc formatting utilities.
- Important symbols/configuration: SAD bit masks and rate tables; `snd_pcm_hw_constraint_eld()` with rules `eld_limit_rates()` and `eld_limit_channels()`; ELD parser `snd_parse_eld()`; debug/display helpers `snd_show_eld()` and `snd_print_eld_info()`.
- Dependencies: DRM ELD/EDID helpers (`drm_eld_sad()`, `drm_eld_sad_count()`), HDMI audio coding enums, ALSA hw-rule APIs, and procfs/debug infrastructure.
- Integration role: connects DRM sink metadata to ALSA runtime constraints so HDMI/DP PCM streams expose only supported channel/rate combinations. It also converts raw ELD bytes into a parsed structure for drivers and diagnostics.
- Risks: parser explicitly treats input as potentially “totally rubbish”; many branches exist to reject malformed lengths and unexpected coding types. Constraint logic compresses some compressed-format rate semantics into rate-family masks, so understanding those transformations matters when debugging HDMI capability mismatches.
- Study notes: `sad_rate_mask()` and `sad_max_channels()` encode the policy mapping from HDMI coding types to ALSA constraints; `snd_parse_eld()` is the authoritative validation path before showing or constraining anything.
