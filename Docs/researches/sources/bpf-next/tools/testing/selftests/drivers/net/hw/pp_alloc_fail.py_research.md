# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/pp_alloc_fail.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/pp_alloc_fail.py`
Purpose: inject failures into `page_pool_alloc_netmems` and verify traffic still flows while `rx-alloc-fail` stats rise plausibly. Important pieces are `_enable_pp_allocation_fail()` and `_disable_pp_allocation_fail()` writing debugfs `fail_function`, `GenerateTraffic` for sustained load, and `test_pp_alloc()` which thresholds both packet continuity and failure counts, then perturbs ring size via `ethtool -G`. Dependencies are debugfs fault injection, `NetDrvEpEnv`, `NetdevFamily.qstats_get()`, `GenerateTraffic`, and `ethtool`; integration role is resilience testing for RX buffer allocation failure paths. Risks/study notes: heavily kernel-config dependent, manipulates global fault-injection knobs, and uses heuristic thresholds so skips rather than hard-fails are common when a driver exposes stats differently.
