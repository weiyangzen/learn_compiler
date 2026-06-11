# Research: sources/binutils-gdb/opcodes/ip2k-asm.c

Source group: `group-000552-1ce4feaf70bd`
Grouped report: `Docs/researches/groups/group-000552-1ce4feaf70bd_research.md`

## `sources/binutils-gdb/opcodes/ip2k-asm.c`
- Purpose: machine-generated CGEN assembler frontend for IP2K, implementing operand parsing, regex-based instruction prefiltering, and final instruction assembly.
- Important symbols/config:
  - File is explicitly generated; local edits are not intended.
  - Custom operand parsers:
    - `parse_fr` handles register names plus special address forms like `(IP)`, `offset(DP)`, `offset(SP)`, and plain FR addresses.
    - `parse_addr16` splits 16-bit addresses into high/low relocatable pieces.
    - `parse_addr16_cjp` handles call/jump/page encodings and enforces even byte addresses.
    - `parse_lit8` parses 8-bit literals and `%bank/%lo8data/%hi8data/...` relocation operators.
    - `parse_bit3` supports `%bit`, `%msbbit`, `%lsbbit`.
  - `ip2k_cgen_parse_operand` dispatches by operand enum into field storage in `CGEN_FIELDS`.
  - `ip2k_cgen_build_insn_regex` translates syntax strings into anchored regexes for quick candidate filtering.
  - `parse_insn_normal` is the generic syntax-driven parser.
  - `ip2k_cgen_assemble_insn` is the top-level entry that tries candidate instructions, parses operands, inserts bits, and returns the matched `CGEN_INSN`.
- Dependencies:
  - Uses CGEN infrastructure heavily: `CGEN_CPU_DESC`, `CGEN_INSN`, `CGEN_FIELDS`, syntax macros, `cgen_parse_*`, `CGEN_INSERT_FN`, hashed instruction lookup.
  - Includes IP2K description/opcode headers (`ip2k-desc.h`, `ip2k-opc.h`) and BFD relocation codes.
  - Uses `xregex`, `libiberty`, and `safe-ctype`.
- Integration role:
  - This is the target-specific assembler half of CGEN for IP2K.
  - It sits between textual assembly input and encoded instruction bytes/queued relocations.
  - Custom parsers encode IP2K syntax quirks that generic CGEN parsing cannot express directly.
- Risks:
  - Generated code can be verbose and hard to patch safely; changes should usually happen in generator inputs.
  - Some parsing behavior is intentionally permissive/truncating, e.g. `parse_lit8` masks to 8 bits.
  - Regex prefiltering is heuristic; real parsing still must reject false positives.
  - Error reporting quality depends on `CGEN_VERBOSE_ASSEMBLER_ERRORS`.
- Study notes:
  - Focus first on the custom parsers; they contain the IP2K-specific behavior.
  - The rest follows a standard CGEN pattern: lookup candidates, regex filter, parse operands, insert bits, emit relocations.
