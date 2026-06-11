# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace.c`
- Purpose: main exhaustive ptrace regression suite for arm64 FP/FPSIMD, SVE, streaming SVE, ZA, ZT, and FPMR state.
- Important symbols/config: large global input/expected/output buffers sized with kernel sigcontext macros; `test_config` models input/expected VL and `SVCR`; `test_definition` encapsulates each write scenario; `base_test_defs`, `sve_test_defs`, `za_test_defs`, `zt_test_defs` build the matrix.
- Dependencies: `ptrace`, `process_vm_readv`, `prctl(PR_SVE_SET_VL/PR_SME_SET_VL)`, `getauxval` HWCAP/HWCAP2, arm64 regset ABI headers, `kselftest`.
- Integration role: orchestrates child setup (`load_and_save()` in assembly), parent-side regset reads/writes, cross-checks kernel ptrace ABI against child-visible saved state, and enumerates supported VL combinations.
- Risks: heavy combinatorics; correctness depends on subtle architecture rules about SM/ZA/FA64/VL changes flushing other state. There are a few likely bugs/typos worth study: `check_ptrace_values_sve()` and `check_ptrace_values_ssve()` use global `svcr_in` instead of `config->svcr_in`; `fpmr_out` is not explicitly zeroed on supported systems in `set_initial_values`; support predicates are easy to misread because they encode architectural invalid combinations rather than mere feature presence.
- Study notes: good reference for Linux arm64 regset ABI layout and side effects of writing one vector state via another regset format.
