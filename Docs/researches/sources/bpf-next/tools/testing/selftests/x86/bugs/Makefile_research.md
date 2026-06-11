# Research: sources/bpf-next/tools/testing/selftests/x86/bugs/Makefile

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/bugs/Makefile`
- Purpose: registers Python-based x86 bug-mitigation tests with kselftest.
- Important symbols/config: `TEST_PROGS` includes the four ITS-related scripts; `TEST_FILES := common.py` ensures helper distribution.
- Dependencies: `../../lib.mk` and a Python runtime on the target.
- Integration role: packages the bug tests as executable selftests plus a shared support module.
- Risks/study notes: external Python dependencies are deferred to runtime checks inside the scripts.
