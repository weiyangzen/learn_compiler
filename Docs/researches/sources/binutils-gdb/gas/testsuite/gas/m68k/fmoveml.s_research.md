# Research: sources/binutils-gdb/gas/testsuite/gas/m68k/fmoveml.s

Source group: `group-000254-aea664fd4643`
Grouped report: `Docs/researches/groups/group-000254-aea664fd4643_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/m68k/fmoveml.s`
- Purpose: verifies GAS handling of `fmoveml` and `fmovemx`, covering FP control-register moves, FP register-list moves, and mask/immediate forms.
- Important symbols: `foo` is the entry label; `sym = 0x22` provides a symbolic immediate for one `fmovemx` case.
- Key instructions/configuration: `fmoveml` covers `%fpcr/%fpsr/%fpiar` individually and in combined lists, to memory, from memory, and through `%d0`/`%a0`; `fmovemx` covers register lists (`%fp1/%fp3`, `%fp0-%fp7`), memory transfers, immediate masks like `&1`, `&0xff`, `&0x11`, register-mask transfers via `%d0`, and a symbolic mask `&sym`.
- Dependencies: requires the m68k FPU backend, register-list parser, and the syntax difference between control-register lists and FP data-register lists.
- Integration role: regression coverage for encoding/decoding direction, register-list normalization, and mask-based `fmovemx` forms.
- Risks/study notes: order-sensitive lists such as `%fpsr/%fpcr` and `%fpiar/%fpsr/%fpcr` matter; this file is useful for studying how GAS maps textual register lists onto bitmasks.
