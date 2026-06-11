# Research: sources/bpf-next/drivers/net/wan/framer/framer-core.c

Source group: `group-002717-e87ea6daf982`
Grouped report: `Docs/researches/groups/group-002717-e87ea6daf982_research.md`

## `sources/bpf-next/drivers/net/wan/framer/framer-core.c`
- Purpose: generic framer framework implementing framer objects, runtime-power helpers, init/power/config/status APIs, notifier delivery, device-tree lookup/provider registration, and devm wrappers.
- Important symbols/config: `struct class framer_class`, provider list and mutex, `framer_init()/exit()/power_on()/power_off()`, notifier APIs, `framer_get()/put()`, `framer_create()/destroy()`, provider registration helpers, and polling support via `FRAMER_FLAG_POLL_STATUS`.
- Dependencies: generic device core, devres, OF phandles, device links, runtime PM, optional regulator named `"framer"`, notifier chains, workqueues, and exported kernel framer headers.
- Integration role: sits between provider drivers (for example `pef2256.c`) and consumer drivers (for example `fsl_qmc_hdlc.c`). It standardizes lifecycle, power, lookup, and status propagation.
- Risks: lifecycle counters `init_count` and `power_count` are decremented without local misuse guards, so bad caller sequencing can underflow logically. Polling requeues itself every second until explicitly canceled. `framer_provider_of_lookup()` returns `-EPROBE_DEFER` for “provider not yet present”, so consumers must tolerate deferral-heavy probe order.
- Study notes: lookup flow is OF-centric: `framer_get()` -> phandle/parent resolution -> provider `of_xlate()` -> `get_device()`/`module_get()`/`device_link_add()`. Status change delivery can be interrupt-driven (`framer_notify_status_change()`) or polling-driven when providers set `FRAMER_FLAG_POLL_STATUS`.
