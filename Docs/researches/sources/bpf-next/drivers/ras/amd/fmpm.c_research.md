# Research: sources/bpf-next/drivers/ras/amd/fmpm.c

Source group: `group-003120-21dd095f94c5`
Grouped report: `Docs/researches/groups/group-003120-21dd095f94c5_research.md`

## `sources/bpf-next/drivers/ras/amd/fmpm.c`
- Purpose: implements a FRU Memory Poison Manager that records persistent CPER-based poison metadata per FRU, retires affected memory rows, and exposes stored entries through debugfs.
- Important symbols: packed CPER-like structs `cper_sec_fru_mem_poison`, `cper_fru_poison_desc`, and `fru_rec`; init path `fru_mem_poison_init()`; runtime notifier `fru_handle_mem_poison()`; persistence helpers `get_saved_records()`, `save_new_records()`, and `update_record_on_storage()`.
- Configuration/state: module parameter `max_nr_entries`; per-system limits `max_nr_fru`, `spa_nr_entries`, `max_rec_len`; persistent cache in `fru_records`; translated SPA cache in `spa_entries`; synchronization via `fmpm_update_mutex`.
- Dependencies: ACPI ERST (`erst_*`), CPER types, x86 MCE notifier chain, ATL conversion/retirement APIs from `drivers/ras/ras.c` and `amd/atl`, topology/PPIN helpers, and RAS debugfs root.
- Integration role: this sits above ATL. ATL translates/retire addresses; FMPM groups them by FRU/socket, persists them across boots, replays retirements on startup, and publishes a debugfs table of FRU entries plus translated SPAs.
- Risks: the design is intentionally MI300-biased and documents that limitation; record ABI is locally defined, not shared from a standard header; failure to persist any initial record aborts init; address deduping masks out MI300 column bits and `row[13]`, which is correct only for the encoded row-retirement model here.
- Study notes: read the implementation notes first, then trace the lifecycle: boot-time record allocation/init, restore from ERST, runtime MCE ingestion, record dedupe/update, and later debugfs visibility.
