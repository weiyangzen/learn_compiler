# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/fib.sh`
- Purpose: extensive FIB offload API test for IPv4/IPv6 add/replace/delete/replay/flush/error paths using netdevsim’s FIB notifier listener.
- Important symbols/config: delegates many core checks to `fib_offload_lib.sh`; uses debugfs `fib/fail_route_delete` and devlink resource sizing to force failures.
- Integration role: combines route operations in `testns1` with devlink reload/resource limits to validate offload bookkeeping and notifier rollback behavior.
- Dependencies: `lib.sh`, `fib_offload_lib.sh`, `devlink_lib.sh`, `ip`, `devlink`, debugfs.
- Risks: depends on helper library semantics not shown here; stateful resource resizing and two passes of `tests_run` under different `fib_notify_on_flag_change` settings amplify cleanup sensitivity.
- Study notes: error-path sections are the visible custom logic; they show how resource exhaustion is induced and how delete-failure leaks are probed indirectly.
