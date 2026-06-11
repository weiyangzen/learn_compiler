# Research: sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-reg.h

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8195/mt8195-reg.h`
- Purpose: register map header for the MT8195 audio front end; it defines MMIO offsets, SRAM bounds, and bitfield helpers used by the MT8195 ALSA SoC driver stack.
- Important symbols/configuration: `AFE_SRAM_BASE`/`AFE_SRAM_SIZE` define the on-chip audio SRAM window; `AFE_MAX_REGISTER` caps the valid register range at `AFE_GASRC19_NEW_CON14`. Large register families are grouped by function: top control and IRQ (`AUDIO_TOP_CON*`, `ASYS_IRQ*`, `AFE_IRQ*`), memory interfaces (`AFE_DL*`, `AFE_UL*`), interconnect matrices (`AFE_CONN*`, `AFE_CONN*_5`, secure-mask variants), DMIC/ADDA blocks, ETDM I/O, GASRC/ASRC blocks, and security/loopback controls.
- Bitfield helpers matter more than raw offsets for driver logic. Examples: PCM framing in `PCM_INTF_CON1/2`, multi-pin phone/SPDIF input formatting in `AFE_MPHONE_MULTI_*`, MTKAIF protocol/delay bits, DMIC voice/IIR/source bits, ETDM channel/word/clock selection macros, DPTX channel-width enablement, and ADDA source/gain/loopback controls.
- Dependencies: relies on kernel bit macros like `BIT()` and `GENMASK()`. It is a pure definition header and assumes higher-level code will pair offsets with `regmap`/MMIO accessors.
- Integration role: acts as the ABI contract between MT8195 driver code and hardware. Other source files will use these constants to build masks, preserve register caches, configure clocks, and route audio paths without embedding magic numbers.
- Risks: this file is very broad and manually maintained; naming drift, duplicate semantics across `_CONN` and `_SECURE_MASK_CONN` banks, or wrong shift/mask composition would silently misprogram hardware. Several helper macros accept raw `x` and do not mask aggressively beyond local field width, so callers must validate inputs.
- Study notes: treat it as a hardware index. Start with high-value clusters actually consumed by code paths: top clock gating, memif base/end/current registers, ETDM/DMIC/ADDA helpers, then the interconnect banks. The repeated register families imply matrix-style routing hardware rather than bespoke point-to-point paths.
