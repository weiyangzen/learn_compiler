# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/zt-ptrace.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/zt-ptrace.c`
- Purpose: ptrace test for SME2 `ZT0`, including read behavior with ZA disabled, write/read round-trip, and side effects on ZA enablement.
- Important symbols: `get_za()/set_za()`, `get_zt()/set_zt()`, `ptrace_za_disabled_read_zt`, `ptrace_set_get_zt`, `ptrace_enable_za_via_zt`.
- Dependencies: `NT_ARM_ZA`, `NT_ARM_ZT`, `PR_SME_GET_VL`, SME2 HWCAP.
- Integration role: exercises newly added ZT regset semantics separately from the broader ptrace suite.
- Risks/study notes: `ptrace_enable_za_via_zt()` appears logically inverted in two places: it treats successful `get_za()` as failure (`if (get_za(...))`) and then flags non-zero ZA data as an error even though message says it “should be non-zero.” Worth treating as a likely buggy test or intentionally catching a kernel contract nuance that needs confirmation.
