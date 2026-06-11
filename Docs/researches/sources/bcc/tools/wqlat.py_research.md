# Research: sources/bcc/tools/wqlat.py

Source group: `group-000083-feb68c6be9ae`
Grouped report: `Docs/researches/groups/group-000083-feb68c6be9ae_research.md`

## `sources/bcc/tools/wqlat.py`
Purpose: histogram workqueue latency from `workqueue_queue_work` to `workqueue_execute_start`, globally or per workqueue. Important symbols/configuration: `wq_val_t`, `start` hash keyed by work address, optional `wq_key_t` when `--workqueues` is set, tracepoint handlers for queue and execute start, `FACTOR` substitution for ns/us mode, and optional exact-name filter `FILTER_WQ`. Dependencies/integration: BCC tracepoint macros, `TP_DATA_LOC_READ_STR` for tracepoint string extraction, `BPF_HISTOGRAM`, and Python `print_log2_hist`. Risks/study notes: work is keyed by `args->work` pointer, so reuse or missing queue events can skew latency; workqueue names are bounded to 24 bytes and user input is rejected at or above that length.
