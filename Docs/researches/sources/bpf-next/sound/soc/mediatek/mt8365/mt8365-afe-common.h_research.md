# Research: sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-common.h

Source group: `group-004374-c83337696490`
Grouped report: `Docs/researches/groups/group-004374-c83337696490_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8365/mt8365-afe-common.h`
- Purpose: central private definitions for the MT8365 audio driver: IDs, enums, per-DAI/per-platform state, helper tables, and function prototypes shared across source files.
- Important symbols/configuration: enumerates memifs (`MT8365_AFE_MEMIF_*`), backend/virtual DAIs, IRQ IDs, top clock gates, clock IDs, APLL IDs, PCM format IDs, sample-rate encodings, debugfs groups, channel-merge and GASRC routing enums. `struct mt8365_afe_private` is the key driver state object holding clocks, regmap handles, SRAM info, refcounts, mux selections, and DAI-private storage.
- Inline helpers `rx_frequency_palette()`, `AutoRstThHi()`, and `AutoRstThLo()` hardcode sample-rate-dependent tuning constants for ASRC/related blocks; supported rates are explicit and non-table-driven.
- Dependencies: includes core ALSA headers, Linux clock/regmap/list APIs, Mediatek common AFE base header, and `mt8365-reg.h`.
- Integration role: this is the contract that ties the platform driver, clock code, and DAI modules together. Enum values are used as array indices throughout the implementation, so ordering is semantically important.
- Risks: many enums are positional and shared across arrays; inserting/reordering entries would break runtime lookup. Some duplicated rate enums exist (`MT8365_FS_*` and `FS_*HZ`) for different hardware encodings, which increases confusion risk. `dai_priv` is untyped `void *`, so callers must keep ID-to-struct pairing correct.
- Study notes: this header is the best starting point for architecture. Read the memif/backend enums and `mt8365_afe_private` first, then use the prototypes at the end to locate feature implementations across files.
