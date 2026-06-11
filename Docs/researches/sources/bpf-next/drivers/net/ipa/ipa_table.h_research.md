# Research: sources/bpf-next/drivers/net/ipa/ipa_table.h

Source group: `group-002686-943646f240e1`
Grouped report: `Docs/researches/groups/group-002686-943646f240e1_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_table.h`
- Purpose: public interface for IPA table management.
- Important symbols: exposes validation (`ipa_filtered_valid()`, `ipa_table_mem_valid()`), capability query (`ipa_table_hash_support()`), setup/config/reset/flush lifecycle, and DMA allocation lifetime (`ipa_table_init()/ipa_table_exit()`).
- Integration: callers need `struct ipa` and must sequence early init before setup/config; reset is partitioned by `modem` boolean rather than whole-table reset.
- Risk/study note: the header is intentionally thin; most behavior is version- and memory-layout-sensitive and lives in `ipa_table.c`.
