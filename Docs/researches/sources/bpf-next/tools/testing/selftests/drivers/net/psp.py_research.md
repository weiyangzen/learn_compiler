# Research: sources/bpf-next/tools/testing/selftests/drivers/net/psp.py

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/psp.py`
Purpose: Python kselftest suite for PSP-capable net drivers, validating device discovery, key rotation, association setup, data path behavior, MSS handling, stale key detection, and device removal behavior. Important symbols: `_init_psp_dev()` enables all supported PSP versions and defers restoration; `_make_clr_conn()` / `_make_psp_conn()` coordinate with the remote responder; `_send_careful()`, `_check_data_rx()`, `_check_data_outq()` exercise buffered TCP behavior; test builders generate per-PSP-version and per-IP-version cases. Dependencies: `lib.py` test harness helpers, `PSPFamily` netlink bindings, `NetDrvEpEnv`, and the companion `psp_responder` process. Integration role: this is the client/controller side of an end-to-end PSP validation loop. Risks/study notes: protocol framing with the responder is string-based and stateful, so command ordering matters; several checks assume deterministic queue/outq timing and may be sensitive to driver latency or remote teardown races.
