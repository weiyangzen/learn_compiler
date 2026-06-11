# Research: sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.h

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/pcxhr/pcxhr_mix22.h`
- Purpose: public declarations and HR22-specific level-range constants.
- Important symbols:
  - HR22 init/clock/GPIO/IEC958 APIs.
  - Analog level bounds: `HR222_LINE_PLAYBACK_*`, `HR222_LINE_CAPTURE_*`, `HR222_MICRO_CAPTURE_*`.
- Dependencies/integration:
  - Included by generic PCM, firmware, and mixer code to branch into HR22-specific behavior.
- Risks:
  - User-visible control ranges in mixer code rely directly on these constants matching the low-level programming tables and TLV scales.
- Study notes:
  - This header is the compact contract for “stereo card” specialization.
