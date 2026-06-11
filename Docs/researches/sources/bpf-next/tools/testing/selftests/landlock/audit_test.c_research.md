# Research: sources/bpf-next/tools/testing/selftests/landlock/audit_test.c

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/audit_test.c`
- Purpose: comprehensive Landlock audit logging test suite covering domain allocation/deallocation logs, thread vs process identity, fork/TSYNC inheritance of logging flags, and exec/subdomain logging behavior.
- Important symbols/config: `matches_log_signal()` defines the signal-denial regex; fixtures `audit`, `audit_flags`, and `audit_exec` manage audit socket/filter lifecycle; fixture variants enumerate `LANDLOCK_RESTRICT_SELF_LOG_*` flag combinations.
- Major test coverage:
  - `layers`: stacks many domains, verifies monotonic domain IDs, max-layer failure, and LIFO deallocation records.
  - `thread`: proves the logged PID is TGID, not TID.
  - `log_subdomains_off_fork`, `log_subdomains_off_tsync`, `tsync_override_log_subdomains_off`: exercise inheritance/override semantics for `LOG_SUBDOMAINS_OFF` with fork and TSYNC.
  - `audit_flags/signal`: matrix test for same-exec/subdomain/new-exec logging flags.
  - `audit_exec/signal_and_open`: cross-exec behavior using helper binary `wait-pipe-sandbox`.
- Dependencies/integration: uses `audit.h` for audit plumbing and `common.h` for capability handling, binary paths, and kselftest harness macros. Requires Landlock syscalls, audit netlink control, threads, pipes, and helper executables from the Makefile.
- ABI/binary-relevant details: validates visible audit-side semantics of `landlock_restrict_self()` flags, including special `ruleset_fd = -1` paths and TSYNC propagation, not just syscall return codes.
- Risks: timing/order sensitivity is high because tests coordinate forked children, threads, pipes, and async audit records; they assume precise audit message wording and helper-binary names; failure cleanup relies on temporary capability elevation.
- Study notes: this is the best entry point for understanding recent Landlock audit semantics because it encodes expected user-visible behavior as end-to-end tests rather than isolated syscall checks.
