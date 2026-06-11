# Research: sources/bpf-next/drivers/hte/hte.c

Source group: `group-001874-86109fd5334e`
Grouped report: `Docs/researches/groups/group-001874-86109fd5334e_research.md`

## `sources/bpf-next/drivers/hte/hte.c`
- Purpose: HTE subsystem core. It manages provider registration, consumer timestamp descriptor lifecycle, callback dispatch, enable/disable state, DT lookup, and debugfs accounting.
- Important symbols: `struct hte_device` owns one provider and a flex-array of `struct hte_ts_info`; `hte_ts_get()` binds a consumer descriptor to a provider line after DT/platform translation; `hte_request_ts_ns()` / `hte_ts_put()` allocate and release active timestamp delivery; `hte_push_ts_ns()` is the provider-to-core ingress path that sequences callbacks and optional secondary workqueue callbacks.
- Dependencies/integration: providers must implement `struct hte_ops` and call `devm_hte_register_chip()`; consumers use `hte_init_line_attr()`, `hte_ts_get()`, `hte_request_ts_ns()` or the devm wrapper. DT consumers use `timestamps` and `timestamp-names`.
- Risks: provider matching for platform consumers depends on `match_from_linedata`; `hte_ts_put()` can flush queued secondary callback work and therefore is explicitly sleepable; the code assumes provider `chip->nlines` is stable and uses it to index the flex-array directly. State is tracked by bitflags rather than refcounts, so misuse of request/register/disable order returns `-EUSERS`/`-EINVAL`.
- Study notes: `hte_bind_ts_info_locked()` and `__hte_req_ts()` are the two phases of consumer setup: reserve a line, then activate it. Debugfs is per-provider and per-line, exposing requested count and dropped timestamps.
