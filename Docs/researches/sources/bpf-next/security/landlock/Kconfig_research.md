# Research: sources/bpf-next/security/landlock/Kconfig

Source group: `group-004197-9e1b14e31595`
Grouped report: `Docs/researches/groups/group-004197-9e1b14e31595_research.md`

## `sources/bpf-next/security/landlock/Kconfig`
- Purpose: Kconfig for enabling Landlock and its KUnit tests.
- Important symbols/config: `SECURITY_LANDLOCK` selects `SECURITY_NETWORK` and `SECURITY_PATH`; `SECURITY_LANDLOCK_KUNIT_TEST` depends on `KUNIT` and `SECURITY_LANDLOCK`.
- Dependencies: generic `SECURITY` support, optional `KUNIT_ALL_TESTS`, and documentation references for runtime usage/testing.
- Integration role: build-time gate for the Landlock LSM and test coverage.
- Risks: help text notes that enabling the symbol is not sufficient by itself; `landlock,` must also be prepended to `CONFIG_LSM` to activate at boot.
- Study notes: no implementation here, but the config explicitly documents the three userspace syscalls and the test invocation path.
