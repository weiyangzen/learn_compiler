# Research: sources/bpf-next/tools/testing/selftests/x86/thunks.S

Source group: `group-004676-3814842a98d2`
Grouped report: `Docs/researches/groups/group-004676-3814842a98d2_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/thunks.S`
Purpose: 64-bit assembly thunk to call 32-bit code and return to long mode. Important symbols: `call32_from_64`; it saves callee-preserved regs/flags, stores original `%rsp` at the top of the 32-bit stack buffer, far-returns to compat mode (`0x23`), calls `%esi`, then far-jumps back to `0x33`. Dependencies/integration: used by mixed-bitness tests like `sysret_ss_attrs.c`; assumes Linux user CS selectors `0x23/0x33`. Risks/study notes: selector values and stack layout are hardcoded ABI assumptions; any environment without standard compat segments will fail.
