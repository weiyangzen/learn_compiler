# Research: sources/bpf-next/tools/testing/selftests/x86/Makefile

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/Makefile`
- Purpose: multi-bitness build matrix for x86 userspace selftests, including 32-bit-on-64-bit coverage and target-specific extra objects/flags.
- Important symbols/config: `CAN_BUILD_I386`, `CAN_BUILD_X86_64`, `CAN_BUILD_WITH_NOPIE` from `check_cc.sh`; target groups `TARGETS_C_BOTHBITS`, `*_32BIT_ONLY`, `*_64BIT_ONLY`, `*_32BIT_NEEDED`; pattern rules for `%_32` and `%_64`.
- Dependencies: working C compiler(s), optional multilib support, shared `helpers.h`, `../lib.mk`, and extra assembly files like `thunks.S`, `clang_helpers_*.S`, `xstate.c`.
- Integration role: decides what subset of x86 tests can be built on the host, emits warnings when 32-bit support is missing, and attaches per-binary flags for static linking, NX stack, or ISA masking.
- Risks: capability probing is compile-only and may not reflect runtime kernel support; some targets are included in both 32/64 sets only if both compilers work; `-no-pie` handling is workaround-heavy for clang.
- Study notes: `extra-files` macro avoids passing headers as compilation inputs, specifically to keep clang happy.
