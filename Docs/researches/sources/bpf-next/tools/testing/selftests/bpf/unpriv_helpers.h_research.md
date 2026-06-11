# Research: sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.h

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/unpriv_helpers.h`
- Purpose: minimal declaration header for unprivileged-test gating.
- Important symbols/config: `UNPRIV_SYSCTL` string constant and `get_unpriv_disabled()`.
- Dependencies/integration: included by tests that need to skip/fail based on host kernel policy.
- Risks/study notes: small but central to keeping policy-sensitive tests deterministic.
