# Research: sources/bpf-next/drivers/thermal/devfreq_cooling.c

Source group: `group-003363-4472921e3793`
Grouped report: `Docs/researches/groups/group-003363-4472921e3793_research.md`

## `sources/bpf-next/drivers/thermal/devfreq_cooling.c`
- Purpose: bridges `struct devfreq` devices into the thermal framework as cooling devices, either frequency-capped only or power-aware via Energy Model / OPP data.
- Key symbols: `struct devfreq_cooling_device`; `devfreq_cooling_set_cur_state()` maps cooling state to PM QoS max-frequency requests; `devfreq_cooling_get_requested_power()`, `state2power()`, `power2state()` provide IPA/power-allocator hooks; `devfreq_cooling_gen_tables()` is the non-EM fallback.
- Dependencies/integration: uses devfreq, PM QoS, OPP, EM, thermal core, and optional `devfreq_cooling_power` callbacks; registration entry points are `of_devfreq_cooling_register*_...`, `devfreq_cooling_em_register()`, and `devfreq_cooling_unregister()`.
- Risks/study notes: EM frequencies are kHz while some local paths use Hz and convert explicitly; power estimation depends on `df->last_status` and simple utilization normalization; fallback table is static and TODO notes it will not react to later OPP changes; unregister always calls `em_dev_unregister_perf_domain()` if EM was auto-registered.
