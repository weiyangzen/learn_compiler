# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fp-pidbench.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-pidbench.S`
- Purpose: tiny arm64 syscall-overhead benchmark that compares `getpid` cost before SVE use, after one SVE instruction, per-syscall SVE use, and non-SVE execution after SVE.
- Important symbols: `test_loop` macro wraps timing with `CNTVCT_EL0`; `_start` prints iteration count, probes SVE via `ID_AA64PFR0_EL1`, uses `rdvl`.
- Dependencies: `asm/unistd.h` for syscall numbers, local `assembler.h` helpers (`puts`, `putdec`), `.arch_extension sve`.
- Integration role: standalone selftest binary intended to isolate kernel/userspace vector-state transition cost from libc/toolchain effects.
- Risks/study notes: direct EL1 feature register read assumes visibility from EL0 in the test environment; timing uses raw counter without frequency normalization; the “no hwcap in asm” comment explains why support detection is ad hoc.
