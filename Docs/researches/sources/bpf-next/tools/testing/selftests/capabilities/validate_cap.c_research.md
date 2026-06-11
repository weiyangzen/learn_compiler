# Research: sources/bpf-next/tools/testing/selftests/capabilities/validate_cap.c

Source group: `group-004607-cdb5cbb25dd6`
Grouped report: `Docs/researches/groups/group-004607-cdb5cbb25dd6_research.md`

## `sources/bpf-next/tools/testing/selftests/capabilities/validate_cap.c`
- Purpose: tiny post-`execve()` checker for one capability (`CAP_NET_BIND_SERVICE`) across effective, permitted, inheritable, and ambient sets.
- Important symbols: `bool_arg()` parses expected boolean argv values; main compares live capability state via `capng_have_capability()` and `prctl(PR_CAP_AMBIENT_IS_SET, ...)`; optional `AT_SECURE` reporting is included through `getauxval`.
- Dependencies: `cap-ng`, `prctl`, glibc `getauxval` availability.
- Integration role: trusted assertion endpoint used by `test_execve.c` after each capability-transition scenario.
- Risks: checks only one capability, so it validates propagation rules rather than full-set integrity.
- Study notes: deliberately minimal helper; if this binary is wrong, the whole capability suite gives misleading results.
