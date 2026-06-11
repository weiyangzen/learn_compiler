# Research: sources/bpf-next/tools/testing/selftests/intel_pstate/Makefile

Source group: `group-004620-5efbfa558eab`
Grouped report: `Docs/researches/groups/group-004620-5efbfa558eab_research.md`

## `sources/bpf-next/tools/testing/selftests/intel_pstate/Makefile`
- Purpose: builds helper binaries for the `intel_pstate` selftest and registers the shell driver script.
- Important symbols/config: adds `-Wall`, links `-lm`, normalizes `ARCH` to `ARCH_PROCESSED`, and only builds generated helpers `msr` and `aperf` on x86.
- Integration role: `TEST_PROGS := run.sh` makes the shell harness the official selftest entry point, while `TEST_GEN_FILES` provides compiled helpers consumed by that script.
- Dependencies: standard kselftest `../lib.mk`; x86-only build gating avoids compiling MSR-dependent helpers elsewhere.
- Risks: non-x86 environments still see `run.sh` as the test program, so skip handling is deferred to runtime rather than build time.
