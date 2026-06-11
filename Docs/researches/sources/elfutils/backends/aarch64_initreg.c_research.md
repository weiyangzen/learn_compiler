# Research: sources/elfutils/backends/aarch64_initreg.c

Source group: `group-004703-6a4cfd518993`
Grouped report: `Docs/researches/groups/group-004703-6a4cfd518993_research.md`

## `sources/elfutils/backends/aarch64_initreg.c`
Purpose: fetches live AArch64 registers from a traced thread via `ptrace(PTRACE_GETREGSET)`. It loads general regs, optionally PAC mask, exposes PC via pseudo-register `-1`, PAC instruction mask via `-2`, and truncates FP/SIMD state into 32 `Dwarf_Word` values.

Dependencies: Linux ptrace/user register structs, `NT_PRSTATUS`, `NT_ARM_PAC_MASK`, `NT_FPREGSET`, and the `setfunc` callback contract. Integration role: seeds unwinding/inspection from a live process.

Risks/study notes: PAC mask fallback only zeroes `insn_mask`; other fields are left unused. FP register extraction masks with `0xFFFFFFFF`, so only low 32 bits are preserved despite comment claiming 64-bit usage; that mismatch deserves scrutiny.
