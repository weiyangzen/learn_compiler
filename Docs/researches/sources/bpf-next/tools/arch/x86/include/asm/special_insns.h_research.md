# Research: sources/bpf-next/tools/arch/x86/include/asm/special_insns.h

Source group: `group-004414-27cf9c8bd714`
Grouped report: `Docs/researches/groups/group-004414-27cf9c8bd714_research.md`

## `sources/bpf-next/tools/arch/x86/include/asm/special_insns.h`
- Wraps the `MOVDIR64B` instruction in `movdir64b(void *dst, const void *src)`, using explicit byte encoding and lvalue memory constraints.
- Integration is direct: `io.h` uses it for `iosubmit_cmds512()`. Risk/study note: the comment documents why both operands must be memory lvalues, and the destination must be 64-byte aligned with runtime CPU support checked elsewhere.
