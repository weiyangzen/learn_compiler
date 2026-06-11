# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/Makefile

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/Makefile`
Purpose: build rules for arm64 ABI selftests. Important configuration is `TEST_GEN_PROGS := hwcap ptrace syscall-abi tpidr2`, an explicit extra source dependency for `syscall-abi`, and the special nolibc/static/freestanding rule for `tpidr2`. Integration role: compiles ABI probes that depend on very low-level register/TPIDR behavior. Study note: `tpidr2` is intentionally built without libc because TPIDR2 is expected to be under libc management in normal processes.
