# Research: sources/bpf-next/include/sound/hda_verbs.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/hda_verbs.h`
- Canonical constant set for HD-audio verbs, parameters, widget capabilities, pin config fields, unsolicited response bits, and jack/device enums.
- Important symbols: `AC_VERB_*`, `AC_PAR_*`, `AC_WCAP_*`, `AC_PINCAP_*`, `AC_PWRST_*`, amplifier field macros, HDMI/ELD/DIP definitions, and default configuration bitfields.
- Dependencies: mostly standalone constant header consumed by all HDA layers.
- Integration role: shared ABI/spec vocabulary for controller code, codec parsers, mixers, HDMI paths, and debugging tools.
- Risks/study notes: many values reuse bits in context-specific ways (`AC_PINCAP_LR_SWAP` vs `AC_PINCAP_HDMI`); parsing code must apply the right semantic domain.
