# Research: sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/__init__.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/lib/py/__init__.py`
Purpose: the primary driver selftest Python facade, re-exporting generic net helpers plus local environment/traffic/remote abstractions. Important configuration is `KSFT_DIR` resolution relative to `drivers/net/lib/py`, broad symbol import from `net.lib.py`, and later import of `.env`, `.load`, and `.remote`. Dependencies and integration role mirror the hardware-local wrapper, but this is the canonical source for `NetDrvEnv`, `NetDrvEpEnv`, `NetDrvContEnv`, `GenerateTraffic`, `Remote`, and `Iperf3Runner`. Risks/study notes: duplicated `ksft_not_none` in `__all__` is harmless but shows manual export maintenance.
