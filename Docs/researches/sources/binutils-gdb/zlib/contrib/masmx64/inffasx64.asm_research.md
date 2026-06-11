# Research: sources/binutils-gdb/zlib/contrib/masmx64/inffasx64.asm

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/masmx64/inffasx64.asm`
Purpose: AMD64 MASM implementation of the `inflate_fast` inner decode loop.

Important symbols/configuration:
- Exports `inffas8664fnc`.
- Treats `rcx` as pointer to `struct inffast_ar`, then repurposes `rsp` to point at that struct.
- Implements literal/length decode, distance decode, direct output copies, window wraparound copies, and status returns.
- Writes final `in`, `out`, `bits`, `hold`, and `status` back into the passed struct.

Dependencies:
- Windows x64 ABI, `struct inffast_ar` memory layout from `inffas8664.c`, MASM syntax, zlib Huffman table encoding format.

Integration role:
- Hot-path decompressor used by the wrapper in `inffas8664.c`.

Risks:
- Stack/register save logic is hand-written and nontrivial; easy to invalidate with ABI changes.
- Hard dependency on zlib’s code-table format and wrapper struct offsets.
- Error states are encoded numerically, so caller and callee must stay synchronized.

Study notes:
- There are specialized branches for `dist == 1`, window clipping, and end-of-block handling.
- The file is intentionally low-level; the C wrapper is the right first stop for understanding semantics.
