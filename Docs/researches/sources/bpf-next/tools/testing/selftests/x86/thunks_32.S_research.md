# Research: sources/bpf-next/tools/testing/selftests/x86/thunks_32.S

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/thunks_32.S`
Purpose: 32-bit-to-64-bit thunk that invokes a 64-bit helper and returns to compat mode. Important symbols: `call64_from_32`; saves 32-bit caller-clobbered regs, jumps to `0x33`, calls `%rax`, then far-returns to `0x23` using a relocation workaround. Dependencies/integration: used by `test_syscall_vdso.c` and similar mixed-bitness tests. Risks/study notes: `.type call32_from_64` appears mismatched with symbol name, but executable symbol/export is `call64_from_32`; the relocation hack comment explains why the return label push is split across `.code32/.code64`.
