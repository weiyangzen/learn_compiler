# Research: sources/binutils-gdb/opcodes/z8kgen.c

Source group: `group-000584-88b6df134969`
Grouped report: `Docs/researches/groups/group-000584-88b6df134969_research.md`

## `sources/binutils-gdb/opcodes/z8kgen.c`
Generator for `z8k-opc.h`. It embeds the Z8000 ISA as a compact string DSL in `opt[]` and renders sorted C tables for assembler/opcodes consumers.

Important symbols/configuration:
- `struct op` is the source schema: condition-code/flag effects string, cycle count, operand width (`type`), bit-pattern DSL (`bits`), mnemonic+operand text (`name`), and stable `id`.
- `opt[]` is the authoritative handwritten opcode list. It mixes semantic metadata (`flags`, `cycles`, `type`) with encoding strings such as `"1011 1011 ssN0 1001..."`.
- `args[]` maps operand spellings in mnemonic text to generated `arg_info` expressions; `toks[]` maps bit-pattern tokens to generated `byte_info` expressions and contributes encoded length.
- `translate`, `chewname`, and `chewbits` are the core string-to-C emitters.
- `sub` rewrites `ssss`/`dddd`-style tokens to `ssN0`/`ddN0` for indirect/indexed register forms based on mnemonic syntax.
- `gas()` emits the actual header; `internal()` emits a sorted intermediate view; `main()` selects `-a`, `-t`, or `-h`.

Dependencies and integration role:
- Uses `sysdep.h`, `stdio.h`, and `libiberty.h`; `xmalloc`/`xstrdup` come from libiberty.
- `qsort` with `func()` sorts entries alphabetically by mnemonic, then original `id` for stable intra-mnemonic order.
- The generated output hardcodes macro and opcode-number definitions before emitting `z8k_table[]`, so this tool sits on the ABI boundary between handwritten ISA descriptions and compiled opcode consumers.

Risks and study notes:
- This is heavily string-driven; correctness depends on exact textual agreement between `opt[]`, `args[]`, and `toks[]`.
- `translate()` only prints an error marker on unknown tokens; it does not abort immediately, so bad generator input can yield malformed output rather than a clean failure.
- Opcode enum emission in `gas()` is manually printed, not derived from `opt[]`; adding/removing mnemonics requires keeping those hardcoded `OPC_*` assignments consistent.
- Reused opcode number `188` is intentional in generated output, so consumers must not assume one enum value maps to one mnemonic.
- Capacity assumptions are fixed (`BYTE_INFO_LEN 10`, `arg_info[4]` in generated struct), which constrains future instruction formats.
