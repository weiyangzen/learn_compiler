# Research: sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-reg.h

Source group: `group-004369-ad4dca61284f`
Grouped report: `Docs/researches/groups/group-004369-ad4dca61284f_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8188/mt8188-reg.h`
Purpose: register-definition header for the MT8188 audio frontend (AFE), exposing raw offsets plus many bitfield masks/shifts used by low-level drivers.

- Important symbols/config:
  - Massive register-address catalog: top control/status, IRQs, memifs (`AFE_DL*`, `AFE_UL*`), connection matrices (`AFE_CONN*`), secure-mask mirrors, ETDM, GASRC, SPDIF, ADDA, DMIC, MTKAIF.
  - `AFE_MAX_REGISTER` is pinned to `AFE_CONN183_6`, likely bounding regmap access.
  - Bitfield groups define programming model for power domains (`AUDIO_TOP_CON*`), gains, PCM interface, DMIC, ETDM coworking/format, DPTX, ADDA UL/DL, MTKAIF, GASRC tuning.
- Dependencies:
  - Linux bit macros (`BIT`, `GENMASK`) assumed from includers; this header itself is standalone.
  - Consumed by MT8188 AFE/DAI/clock code, but usage sites are outside the prompt except for MTKAIF-related addresses echoed in the machine driver.
- Integration role:
  - Serves as the authoritative ABI between driver code and MT8188 audio hardware register map.
  - The duplicated numbered register families (`AFE_CONN*`, `AFE_SECURE_MASK_CONN*`, `_5`, `_6`) imply multiple connection-bank pages and secure/non-secure overlays.
- Risks:
  - This is hand-maintained, high-volume constant data; off-by-one or copy/paste errors are hard to spot and propagate directly into hardware programming.
  - Naming consistency matters: consumers will rely on semantic prefixes like `*_MASK`, `*_SHIFT`, `*_VAL`; any mismatch causes subtle register writes.
  - No inline documentation beyond group comments, so semantics of many connection registers must be learned from usage sites or hardware docs.
- Study notes:
  - Treat it as a hardware map, not logic. The value is in grouping: power/clocking, memifs, routing matrix, ETDM, GASRC, secure masks.
  - For behavioral understanding, pair each macro family with its writer functions in the relevant MT8188 source files.
