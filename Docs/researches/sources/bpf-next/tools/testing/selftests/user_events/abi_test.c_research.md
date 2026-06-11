# Research: sources/bpf-next/tools/testing/selftests/user_events/abi_test.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/user_events/abi_test.c`
Purpose: ABI-focused user-events selftest covering registration, enable bits, flags, multi-format events, and process memory semantics across fork/clone. Important symbols: helpers for `DIAG_IOCSREG`, `DIAG_IOCSUNREG`, `DIAG_IOCSDEL`; `reg_enable_multi()` sets `USER_EVENT_REG_MULTI_FORMAT`; fixture uses `USER_EVENT_FIXTURE_SETUP`; tests check immediate bit flips, flag validation, valid bit-size ranges, multi-format directory lifetimes, copy-on-write after `fork()`, and shared-VM behavior after `clone(CLONE_VM)`. Integration role: validates the tracing ABI exposed through `/sys/kernel/tracing/user_events_data` and eventfs entries. Risks/study notes: stateful and root-dependent; multi-format directory lookup scrapes tracefs `format` files, so failures can reflect filesystem propagation as well as ioctl behavior.
