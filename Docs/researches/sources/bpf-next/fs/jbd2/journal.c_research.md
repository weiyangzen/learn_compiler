# Research: sources/bpf-next/fs/jbd2/journal.c

Source group: `group-003596-1fef3579c212`
Grouped report: `Docs/researches/groups/group-003596-1fef3579c212_research.md`

## `sources/bpf-next/fs/jbd2/journal.c`
- Purpose: core JBD2 journal manager for lifecycle, commit-thread scheduling, on-disk superblock handling, feature negotiation, fast-commit coordination, log-space accounting, proc stats, and module-global caches.
- Important symbols: `kjournald2()` drives commit/checkpoint wakeups; `jbd2_journal_*init*`, `jbd2_journal_load()`, `jbd2_journal_destroy()` own journal startup/shutdown; `jbd2_log_start_commit()`, `jbd2_log_wait_commit()`, `jbd2_complete_transaction()` expose commit control; `jbd2_fc_*` controls fast-commit serialization/fallback; `jbd2_journal_write_metadata_buffer()` does shadow/frozen-buffer journal writes with magic escaping; `jbd2_journal_set_features()` / `clear_features()` mutate superblock feature bits and derived limits.
- Dependencies/configuration: relies on `journal_t` / transaction state from `linux/jbd2.h`, block I/O via `buffer_head`/`submit_bh`, kernel thread/timer/waitqueue primitives, procfs, shrinker APIs, and tracepoints. `CONFIG_JBD2_DEBUG` enables runtime debug level and extra assertions. Checksum behavior depends on v1/v2/v3 journal feature bits.
- Integration role: this is the hub that ties transaction logic, recovery, revoke handling, fast commit, checkpoint reclamation, and module cache setup together. Other JBD2 files plug into APIs referenced here such as `jbd2_journal_commit_transaction()`, recovery, revoke tables, and checkpoint cleanup.
- Risks: correctness depends on tight lock ordering between `j_state_lock`, `j_list_lock`, `b_state_lock`, and `j_checkpoint_mutex`; superblock writes must preserve FUA/flush semantics or replay safety breaks; fast-commit state flags (`JBD2_FAST_COMMIT_ONGOING`, `JBD2_FULL_COMMIT_ONGOING`) are easy to mishandle; buffer shadow/frozen-data lifetime bugs would corrupt committed metadata.
- Study notes: follow the startup path `journal_init_common()` -> `journal_load_superblock()` -> `jbd2_journal_load()` -> `journal_reset()` -> `jbd2_journal_start_thread()`, then the commit path `__jbd2_log_start_commit()` -> `kjournald2()` -> commit/checkpoint helpers.
