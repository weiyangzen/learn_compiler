# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.h

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.h`
- Purpose: shared bit definitions for `SVCR` state and test feature flags.
- Important symbols: `SVCR_SM`, `SVCR_ZA`; `HAVE_SVE`, `HAVE_SME`, `HAVE_SME2`, `HAVE_FA64`, `HAVE_FPMR`.
- Dependencies: included by C and assembly pieces of the ptrace test.
- Integration role: keeps parent test logic and assembly loader/saver aligned on the bit layout passed in `x0`.
- Risks/study notes: simple header, but any bit drift would silently corrupt feature gating across the whole suite.
