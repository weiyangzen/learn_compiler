# Research: sources/bpf-next/tools/testing/selftests/net/lib.sh

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib.sh`
Shared shell harness for net selftests: defines kselftest status codes, namespace tracking (`NS_LIST`), global result state (`EXIT_STATUS`, `RET`), wait helpers (`busywait`, `slowwait`, counter waiters), namespace/device helpers (`setup_ns`, `cleanup_ns`, `create_netdevsim*`, `cleanup_netdevsim`), tc/JQ inspection helpers, and result/reporting wrappers (`check_err*`, `log_test*`, `tests_run`). It depends heavily on `ip`, `tc`, `jq`, `bridge`, `sysctl`, `modprobe`, and `lib/sh/defer.sh`; it is the integration layer most shell tests source for setup/cleanup and standardized pass/fail handling. Risks: many helpers use `eval`, global mutable state, implicit tool availability, and polling against kernel state; namespace cleanup and command quoting are easy failure points. Study notes: `FAIL_TO_XFAIL` and `ksft_*_merge()` control nuanced result propagation, while the `adf_*` helpers pair mutations with deferred rollback.
