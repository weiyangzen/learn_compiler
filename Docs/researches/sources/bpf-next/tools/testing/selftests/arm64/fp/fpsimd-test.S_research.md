# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fpsimd-test.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fpsimd-test.S`
- Purpose: pure-assembly FPSIMD context-switch integrity test that repeatedly writes deterministic patterns to `V0..V31`, yields, and verifies persistence across preemption and signals.
- Important symbols: `setv/getv` generated accessors, `pattern`, `setup_vreg`, `check_vreg`, signal handlers, `_start` loop.
- Dependencies: local `assembler.h` and `asm-offsets.h`; syscalls only, no libc.
- Integration role: worker binary used directly and as `kernel-test` fallback when AF_ALG/kernel-FP crypto is unavailable.
- Risks/study notes: intentionally fixed `MAXVL_B` to 128-bit FPSIMD lanes; uses signal handlers that corrupt live vector regs to ensure signal return restores state. `check_vreg` depends on `x6` holding vector-byte length from generated accessors/macros, so understanding `assembler.h` is important.
