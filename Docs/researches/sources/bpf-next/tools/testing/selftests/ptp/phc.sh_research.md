# Research: sources/bpf-next/tools/testing/selftests/ptp/phc.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/ptp/phc.sh`
- Purpose: shell selftest for PTP hardware clock control paths via `phc_ctl`.
- Important symbols: test list `settime`, `adjtime`, `adjfreq`; skip code `4`; helpers `require_command`, `phc_sanity`, `check_err`, `log_test`, `cleanup`.
- Dependencies/integration: requires root, a provided PTP device argument, and the external `phc_ctl` tool. Uses kselftest exit conventions.
- Risks/study notes: parses localized command output by forcing `LC_ALL=C`; test precision is integer-second based and assumes device operations complete as expected after `wait`.
