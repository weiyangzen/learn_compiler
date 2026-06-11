# Research: sources/binutils-gdb/zlib/contrib/masmx86/inffas32.asm

Source group: `group-000669-bbdbce75d156`
Grouped report: `Docs/researches/groups/group-000669-bbdbce75d156_research.md`

## `sources/binutils-gdb/zlib/contrib/masmx86/inffas32.asm`
Purpose: 32-bit MASM implementation of `inflate_fast`, with optional MMX path selection.

Important symbols/configuration:
- Exports `_inflate_fast`.
- `inflate_fast_use_mmx` controls runtime MMX selection: `1` undecided, `2` use MMX, `3` no MMX.
- Hard-coded `inflate_state` offsets such as `mode_state`, `wsize_state`, `hold_state`, `lencode_state`.
- `zlib1222sup equ 8` adjusts offsets for newer zlib versions.
- Provides static error strings for invalid literal/length code, invalid distance code, and invalid distance too far back.
- Contains both scalar and MMX decode/copy loops.

Dependencies:
- 32-bit x86 calling conventions, MASM, zlib `inflate_state` and Huffman table layout.

Integration role:
- Specialized inflate fast path for 32-bit Windows/x86 builds using MASM.

Risks:
- Extremely layout-sensitive to zlib internals.
- Runtime CPUID/MMX detection adds architecture complexity and old-CPU-specific code paths.
- The build-time `NO_GUNZIP`/`GUNZIP` mode constants alter `inflate_state->mode` numeric values; mismatches would be catastrophic.

Study notes:
- This file mixes algorithmic logic with CPU feature dispatch; understanding the scalar path first is easier.
- The comments indicate it was translated from `inffas86.c` / `inffast.S`, not maintained as a primary source.
