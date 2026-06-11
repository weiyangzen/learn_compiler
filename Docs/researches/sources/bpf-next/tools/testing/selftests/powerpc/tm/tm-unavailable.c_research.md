# Research: sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-unavailable.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/tm/tm-unavailable.c`
Purpose: verifies FP/VEC state is not corrupted when FP/VEC/VSX unavailable exceptions occur inside transactions under various prior MSR.FP/MSR.VEC states. Important symbols: `Flags`, `expecting_failure()`, `is_failure()`, `tm_una_ping()`, and exception IDs `FP_UNA_EXCEPTION`, `VEC_UNA_EXCEPTION`, `VSX_UNA_EXCEPTION`. Integration role: deep regression test for TM recheckpoint/restore around unavailable exceptions. Risks/study notes: the CR0 decoding and failure-cause logic are subtle; the test permits reschedule-related aborts and retries, so not every abort is a failure.
