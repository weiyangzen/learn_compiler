# Research: sources/bpf-next/drivers/input/tablet/hanwang.c

Source group: `group-002031-1c533eed2a2e`
Grouped report: `Docs/researches/groups/group-002031-1c533eed2a2e_research.md`

## `sources/bpf-next/drivers/input/tablet/hanwang.c`
- Purpose: USB driver for several Hanwang Art Master tablet variants.
- Important symbols/config: `features_array` keys off product ID to per-model packet length and axis/pressure ranges; `hanwang_parse_packet()` interprets tool transitions, pressure/tilt, and pad/wheel packets differently for `ART_MASTER_III`, `HD`, and `II`.
- Dependencies/integration: standard USB input path with coherent DMA buffer and interrupt URB; match rule uses vendor plus interface class/subclass/protocol rather than explicit per-product USB IDs.
- Risks/study notes: packet semantics are model-sensitive and branch heavily on `features->type`; unknown tool/data packets are only debug-logged; Art Master II is treated specially with forced stylus defaults and different pressure decoding.
