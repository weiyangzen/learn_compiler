# Research: sources/binutils-gdb/opcodes/i386-reg.tbl

Source group: `group-000550-b0d33d6e5d46`
Grouped report: `Docs/researches/groups/group-000550-b0d33d6e5d46_research.md`

## `sources/binutils-gdb/opcodes/i386-reg.tbl`

Purpose: declarative register metadata table for i386/x86-64 in GNU opcodes. It enumerates architectural register names and assigns per-register attributes used by downstream assembler/disassembler/debug-info logic. The file comment explicitly states SCFI-sensitive ordering: 8-bit, 16-bit, 32-bit, then 64-bit GPR blocks must remain in relative order.

Important symbols/configuration:
- Entry shape is `name, attrs, prefix-flags, reg-num, dwarf2-32?, dwarf2-64?` as suggested by recurring fields and `Dw2Inval` placeholders.
- Attribute tags include `Class=...` (`Reg`, `RegSIMD`, `RegCR`, `RegDR`, `SReg`, `RegMask`, `RegFP`, `RegBND`), size/type tags (`Byte`, `Word`, `Dword`, `Qword`, `Xmmword`, `Ymmword`, `Zmmword`, `Tmmword`, `Tbyte`), and special roles like `Instance=Accum`, `Instance=RegC`, `BaseIndex`.
- Encoding/prefix selectors include `0`, `RegRex64`, `RegRex`, `RegRex2`, and `RegVRex`, showing how extended register banks are gated by encoding forms.
- DWARF register numbers are embedded directly for many rows; invalid/unavailable mappings use `Dw2Inval`.
- Special non-general rows are intentionally constrained:
  - `rip`/`eip` and `riz`/`eiz` omit `Class=Reg` so they are accepted only for addressing.
  - pseudo names like `eflags`, `rflags`, `fs.base`, `gs.base`, `tr`, `ldtr`, `fcw`, `fsw`, `mxcsr` are marked as `.cfi_*`/debug-oriented aliases rather than normal instruction operands.
  - `st0`..`st7` are backward-compatibility aliases for x87 stack registers.

Dependencies:
- This file depends on an external table-reader/generator understanding tokens such as `Class=...`, `Instance=...`, `RegRex*`, `RegFlat`, `RegIP`, `RegIZ`, and `Dw2Inval`.
- It also depends on consumers honoring the embedded DWARF numbering and the comment-defined ordering constraint.

Integration role:
- Central source of truth for register naming across classic GPRs, segment/control/debug/test regs, MMX/SSE/AVX/AVX512/AMX/MPX banks, x87 regs, and CFI pseudo-registers.
- Bridges textual assembly syntax to operand classification, encoding-extension requirements, and debug-register numbering.
- The inclusion of `r16`-`r31` GPRs and `xmm/ymm/zmm16-31` indicates support for newer extended register encodings beyond legacy x86-64.

Risks:
- Reordering GPR width groups can silently break SCFI-related backend assumptions.
- Incorrect `Class` or size tags can make a register legal in the wrong operand contexts.
- Bad `RegRex`/`RegVRex`/`RegRex2` flags would misclassify encoding availability for extended registers.
- Wrong DWARF numbers or `Dw2Inval` usage would break unwind/debug interoperability.
- Alias rows (`db*`/`dr*`, `st`/`st0`) increase consistency burden; changes must preserve both naming and numbering semantics.

Study notes:
- Read this as data, not executable logic: the semantics live in the token vocabulary and in consumers of the generated table.
- The table is organized by register family; understanding each family’s encoding extension flag is more important than memorizing individual rows.
- The most subtle design choice is selective omission of `Class=Reg` for registers that should parse only in addressing or CFI contexts.
