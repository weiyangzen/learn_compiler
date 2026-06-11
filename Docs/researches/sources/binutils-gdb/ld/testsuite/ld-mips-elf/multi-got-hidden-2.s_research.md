# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s/chunk-5305c3fca8b5-00001-of-00002_research.md` |
| 2 | 262144-390006 | `Docs/researches/chunks/sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s/chunk-5305c3fca8b5-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5305c3fca8b5-00001-of-00002`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s`

This chunk is a MIPS assembly stress fixture, not an algorithmic program. The visible pattern repeats thousands of times: each symbol is exported with `.globl sym_2_N`, defined as a label `sym_2_N:`, and immediately executes `la $2, sym_2_N`. That makes every symbol self-referential and forces the assembler/linker pipeline to materialize an address load relocation for each definition.

Important visible symbols are the generated labels `sym_2_1` through `sym_2_5531` in the chunk, all following the same template. The only visible “configuration” is use of MIPS register `$2` and the `la` pseudo-instruction; `la` is assembler-expanded, so relocation form depends on ABI / PIC / GOT rules outside this chunk. There are no functions, no data sections, and no control-flow structure here; the file’s entire role is bulk symbol generation.

Dependencies are implicit: it relies on the MIPS assembler accepting `la`, on ELF symbol emission from `.globl`, and on a linker test harness elsewhere in `ld/testsuite/ld-mips-elf` to assemble/link/verify results. From the path and the relocation-heavy body, this file likely serves as one shard in a multi-file GOT-related linker test, but the exact harness, flags, and expected outputs are not visible here.

Main risks and study points:
- The file is intentionally brittle to target/ABI differences because `la` expansion can vary with PIC/non-PIC and GOT policy.
- Its correctness is volume-based, so accidental truncation, renumbering gaps, or a missing `.globl` line would silently weaken coverage.
- Because each symbol loads its own address, the key thing to study is relocation pressure, not runtime behavior.
- This chunk is partial: the file clearly continues past `sym_2_5531`, so any count-based conclusions should be treated as incomplete.

### Chunk 2: `chunk-5305c3fca8b5-00002-of-00002`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-hidden-2.s` (chunk)

This chunk is the dense tail of a large MIPS assembly test input. Its visible job is to manufacture a very large number of address-taking relocations by defining thousands of global labels `sym_2_5532` through `sym_2_8192` and, for each one, emitting `la $2, sym_2_N`. In MIPS ELF test terms, that pattern stresses linker handling of symbol-address materialization and GOT allocation pressure; the closing `.hidden __init_array_start` / `.hidden __init_array_end` references add hidden-symbol cases to the same relocation mix.

Important visible symbols and directives:
- `.globl sym_2_N` exports each symbol.
- `sym_2_N: la $2, sym_2_N` defines a label and immediately loads its own address into register `$2` (`v0`), forcing assembler/linker relocation generation.
- `.hidden __init_array_start` and `.hidden __init_array_end` mark those symbols with hidden ELF visibility.
- `sym_3_1` then performs `la $2, __init_array_start` and `la $2, __init_array_end`, explicitly exercising hidden special-section boundary symbols.

Dependencies and integration role:
- Depends on MIPS assembler semantics for `la`, which typically expands into one or more real instructions plus relocations.
- Depends on ELF symbol visibility handling (`.globl`, `.hidden`) and linker support for section-boundary symbols.
- As a linker testsuite input under `ld/testsuite/ld-mips-elf`, this file is meant to be assembled and linked as part of an `ld` regression, not executed for runtime behavior.

Risks and edge cases visible here:
- The test is intentionally brittle with respect to relocation/GOT policy changes: any assembler or linker change in how `la` or hidden symbols are lowered could alter expected output.
- The extreme symbol count means failures may be scale-related rather than logic-related; this chunk exists to push thresholds, not to express normal program structure.
- Because the chunk is repetitive and generated-looking, manual edits are error-prone; consistency of naming and numbering matters to preserve the relocation count/profile.

Study notes:
- Treat the repetition as data, not handwritten logic.
- The two distinct symbol groups matter: bulk exported self-address symbols create volume, while the hidden `__init_array_*` references probe visibility-sensitive handling.
- Since this is only a partial view, conclusions should stay limited to “large relocation/GOT stress input with hidden-symbol coverage,” not any specific expected linker output.
