# Research: sources/bpf-next/tools/testing/selftests/landlock/base_test.c

Source group: `group-004630-6552db5f0b15`
Grouped report: `Docs/researches/groups/group-004630-6552db5f0b15_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/base_test.c`
- Purpose: baseline Landlock userspace API tests focused on syscall argument validation, flag semantics, FD behavior, ruleset transfer, and credential propagation.
- Important symbols/config: uses `LANDLOCK_CREATE_RULESET_VERSION`, optional `LANDLOCK_CREATE_RULESET_ERRATA`, `LANDLOCK_RESTRICT_SELF_*` flags, and common access/right structs such as `landlock_ruleset_attr` and `landlock_path_beneath_attr`.
- Major test coverage:
  - syscall validation/order: `inconsistent_attr`, `abi_version`, `errata`, `create_ruleset_checks_ordering`, `add_rule_checks_ordering`, `restrict_self_checks_ordering`
  - FD semantics: `restrict_self_fd`, `restrict_self_fd_logging_flags`, `ruleset_fd_io`
  - cross-process/cred behavior: `ruleset_fd_transfer`, `cred_transfer`
- Dependencies/integration: uses `common.h` for capability dropping and FD passing helpers. It is pure selftest harness code; most tests operate directly on the Landlock UAPI without audit machinery.
- ABI/binary-relevant details: explicitly checks errno contracts (`EINVAL`, `EFAULT`, `E2BIG`, `EBADF`, `EBADFD`, `EPERM`, `ENOMSG`, `EACCES`) and ordering precedence between invalid flags, invalid sizes, invalid FDs, and privilege requirements.
- Risks: some expectations are tightly coupled to exact kernel errno behavior and validation order; ABI-version expectation `ASSERT_EQ(9, ...)` will need updates as upstream Landlock versions increase.
- Study notes: good reference for syscall contract boundaries and for less common paths such as `KEYCTL_SESSION_TO_PARENT` credential transfer and SCM_RIGHTS ruleset-FD handoff.
