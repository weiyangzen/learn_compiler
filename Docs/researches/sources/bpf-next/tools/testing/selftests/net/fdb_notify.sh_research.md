# Research: sources/bpf-next/tools/testing/selftests/net/fdb_notify.sh

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/fdb_notify.sh`
- Purpose: ensures FDB add/delete operations generate a single notification, not duplicates.
- Important symbols/configuration: `do_test_dup()` runs `bridge monitor fdb`, performs one `bridge fdb add/del`, then counts matching lines in a temp file; individual tests cover bridge, VXLAN (`self`/`master`), and macvlan (`self`/`master`) cases.
- Dependencies/integration: relies on `lib.sh` helpers such as `defer`, `defer_scope_*`, `adf_ip_link_add`, and the shared kselftest shell harness state (`tests_run`, `EXIT_STATUS`).
- Risks/study notes: notification detection is timing-based with sleeps; correctness depends on monitor output containing exactly one matching line for the MAC under test.
