# Research: sources/bpf-next/kernel/ksyms_common.c

Source group: `group-003918-0971a66dd1ff`
Grouped report: `Docs/researches/groups/group-003918-0971a66dd1ff_research.md`

## `sources/bpf-next/kernel/ksyms_common.c`
Purpose: tiny common helper split from kallsyms code to decide whether kernel symbol addresses may be shown to a given credential.

Important symbols/configuration:
- `kallsyms_for_perf()` allows relaxed visibility when `CONFIG_PERF_EVENTS` and `sysctl_perf_event_paranoid <= 1`.
- `kallsyms_show_value(const struct cred *cred)` implements `kptr_restrict` policy with `CAP_SYSLOG` checks via LSM hook `security_capable()`.

Dependencies:
- Depends on global `kptr_restrict`, perf sysctl, and security subsystem capability checks.

Integration role:
- Shared policy decision used by proc/debug output paths that may expose kernel addresses.

Risks:
- Security-sensitive behavior is compact but policy-dense; small changes affect address exposure broadly.
- `kptr_restrict` values fall through intentionally.

Study notes:
- This file is policy only; it does not perform symbol lookup itself.
