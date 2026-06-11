# Research: sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/switch_endian_test.S

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/switch_endian/switch_endian_test.S`
Purpose: full bare-metal-style user binary that sets patterned register state, calls `switch_endian`, executes reversed-byte checker code, flips back, and executes native checker code before printing success/failure through raw syscalls. Important symbols: TOC `pattern`, success/failure strings, included `check-reversed.S` and `check.S`. Integration role: validates syscall semantics and preserved register set across endian switches at the ABI level. Risks/study notes: because this is `_start`-level code with no runtime, any register/clobber assumption is explicit and intentional; reversed instruction encoding is central, not incidental.
