# Research: sources/bpf-next/drivers/net/ipa/ipa_table.c

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_table.c`
- Purpose: owns IPA filter/route table lifecycle in shared DMA memory and IPA-local SRAM. It validates table memory regions, allocates an initialized “zero rule” backing area, issues table-init/reset commands, flushes hash/cache state, and programs per-endpoint/per-route hash tuple config.
- Important symbols: `IPA_ZERO_RULE_SIZE`; `ipa_table_mem()` selects `enum ipa_mem_id`; `ipa_table_hash_support()` gates hashed-table behavior (`IPA_VERSION_4_2` is excluded); `ipa_table_init()` builds the coherent layout `[zero rule][filter bitmap][N zero-rule pointers]`; `ipa_table_setup()` emits `ipa_cmd_table_init_add()` sequences; `ipa_table_reset()` splits AP vs modem ownership; `ipa_table_mem_valid()` records `ipa->filter_count`/`ipa->route_count`.
- Dependencies/integration: tightly coupled to `ipa_mem_find()`, `ipa_cmd_*`, `gsi_trans_*`, `ipa_reg()/reg_*()` helpers, endpoint ownership (`ipa->endpoint[].ee_id`), and version-specific registers/bitfields from `ipa_reg.h`. `ipa_table_config()` is the post-setup register programming phase for hashed lookup masks.
- Risks: logic depends on several hardware-version format shifts: filter bitmap bit numbering changes at `IPA_VERSION_5_0`, hash flush register changes at `v5.0+`, and filter/router cache config registers split at `v5.0+`. Count/offset math is also delicate: filter tables reserve slot 0 for the bitmap, and `ipa_table_addr()` intentionally skips zero rule plus optional bitmap.
- Study notes: read in order `ipa_table_mem_valid()` -> `ipa_table_init()` -> `ipa_table_setup()` -> `ipa_table_config()` -> `ipa_table_reset()/ipa_table_hash_flush()`. The code assumes AP does not actively use filtering/routing rules, but still fully initializes shared state for AP and modem ownership.
