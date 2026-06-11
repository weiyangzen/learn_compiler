# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/fib.sh`
- Purpose: top-level FIB offload API test wrapper that runs shared IPv4/IPv6 route tests inside a dedicated network namespace.
- Key symbols/config: most functions are thin wrappers over `fib_offload_lib.sh`; the locally implemented `ipv4_local_replace()` and `ipv6_local_replace()` test precedence between local-table and main-table routes.
- Dependencies/integration: depends on `devlink_lib.sh`, `fib_offload_lib.sh`, `devlink dev reload ... netns`, and namespace-scoped sysctls `fib_notify_on_flag_change`.
- Risks/study notes: this is primarily orchestration. The two-pass execution with `fib_notify_on_flag_change` set to `1` and `0` broadens coverage of notification paths.
