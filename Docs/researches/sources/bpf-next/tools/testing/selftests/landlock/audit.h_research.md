# Research: sources/bpf-next/tools/testing/selftests/landlock/audit.h

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/audit.h`
- Purpose: shared audit-netlink helper layer for Landlock audit tests. It handles socket setup, audit rule management, message matching, and record draining/counting.
- Important symbols/config: `REGEX_LANDLOCK_PREFIX` encodes the expected audit-log prefix and captures the domain ID; `struct audit_filter`, `struct audit_message`, and `struct audit_records` are the main local data structures; `audit_tv_default` vs `audit_tv_dom_drop` distinguish short negative-test timeouts from longer async deallocation waits.
- Core helpers: `audit_send`/`audit_recv` wrap netlink I/O; `audit_request` performs request/reply exchange; `audit_filter_exe` and `audit_filter_drop` install exclusion rules; `audit_match_record` scans incoming records until both type and regex match; `matches_log_domain_allocated/deallocated` are higher-level Landlock-specific matchers.
- Dependencies/integration: depends on Linux audit/netlink UAPI headers plus kselftest helpers. It is consumed directly by `audit_test.c` and assumes CAP_AUDIT_CONTROL-managed setup/teardown outside some helper calls.
- ABI/binary-relevant details: manually builds `struct audit_rule_data` netlink payloads and interprets `NLMSG_ERROR` replies; the filtering logic depends on audit record types such as `AUDIT_LANDLOCK_ACCESS` and `AUDIT_LANDLOCK_DOMAIN`.
- Risks: regex-based matching is brittle against audit log format changes; asynchronous domain deallocation requires careful timeout handling and can still cause flaky ordering/count assertions; comments note that some domain-count assertions are only safe after prior draining/matching.
- Study notes: the file documents several subtle test hygiene issues, especially stale backlog draining in `audit_init()` and filtering strategy changes needed to observe deallocation records.
