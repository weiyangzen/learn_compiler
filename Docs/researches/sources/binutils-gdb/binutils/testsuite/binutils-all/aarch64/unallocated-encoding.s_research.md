# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/unallocated-encoding.s

Source group: `group-000163-de7e0d212698`
Grouped report: `Docs/researches/groups/group-000163-de7e0d212698_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/aarch64/unallocated-encoding.s`
Purpose: AArch64 SIMD structure-store illegality testcase. It encodes families of `st1`..`st4`-like instructions with deliberately invalid `scale`, `size`, and `S-bit` combinations using `.inst`.

Important symbols/configuration: grouped raw encodings for `.h`, `.s`, and `.d` element forms, each comment describing the specific constraint being violated. Pure decoder-stress input.

Integration role: ensures disassemblers reject or mark as unallocated encodings rather than decoding them as valid AdvSIMD structure stores. It targets bitfield legality tables, not mnemonic spelling.

Risks/study notes: this is dense negative coverage; changes in decoder permissiveness will show up quickly. Comments are the ground truth for intended invalidity.
