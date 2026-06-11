# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/sve-ptrace.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/sve-ptrace.c`
- Purpose: older focused ptrace test for SVE and streaming SVE regsets, including VL changes, inherit flag, FPSIMD-format access, and SVE-data round trips.
- Important symbols/config: `vec_type` table abstracts SVE vs SSVE; `get_sve()/set_sve()`, `ptrace_set_get_vl()`, `ptrace_set_sve_get_sve_data()`, `ptrace_set_fpsimd_get_sve_data()`.
- Dependencies: ptrace regsets `NT_ARM_SVE`/`NT_ARM_SSVE`, `prctl`, sigcontext SVE macros, `kselftest`.
- Integration role: targeted ABI contract tester complementary to the broader `fp-ptrace.c`.
- Risks/study notes: explicitly limits coverage to `TEST_VQ_MAX 17` to avoid huge loops; big-endian paths are skipped for data-interpretation tests; useful for understanding SVE regset header sizing/resizing rules.
