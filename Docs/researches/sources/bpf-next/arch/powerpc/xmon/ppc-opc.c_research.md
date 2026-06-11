# Research: sources/bpf-next/arch/powerpc/xmon/ppc-opc.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/arch/powerpc/xmon/ppc-opc.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/arch/powerpc/xmon/ppc-opc.c/chunk-fd475e1ff81f-00001-of-00002_research.md` |
| 2 | 262144-337128 | `Docs/researches/chunks/sources/bpf-next/arch/powerpc/xmon/ppc-opc.c/chunk-fd475e1ff81f-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fd475e1ff81f-00001-of-00002`

## `sources/bpf-next/arch/powerpc/xmon/ppc-opc.c`

Purpose: this is the core PowerPC instruction metadata file for xmon’s binutils-derived decode/encode logic. In this chunk it defines operand descriptors, operand-specific bitfield pack/unpack helpers, opcode-construction macros, ISA feature aliases, and the first large portion of `powerpc_opcodes[]`.

- Important symbols/configuration: `powerpc_operands[]` is the central operand schema table; each entry provides bitmask/shift plus optional `insert_*` and `extract_*` callbacks and operand flags. The many `#define` aliases (`RA`, `RB`, `BD`, `BO`, `SPR`, `XT6`, etc.) are operand-table indexes used later by opcode entries. Key helpers here include `valid_bo`, `insert_bdm`/`extract_bdp` for branch hint encoding, `insert_fxm` for `mfcr`/`mtcrf` mask rules, `insert_ls`/`insert_esync` for `sync`/`wait` legality, `insert_sprg` for 4-vs-8 SPRG dialect handling, and split-field handlers like `insert_dxd`, `insert_li20`, `insert_xt6`, `insert_xa6`, `insert_xb6`, `insert_xc6`. `num_powerpc_operands` exports the table size.
- Dependencies: heavily depends on `ppc.h` for `ppc_cpu_t`, `struct powerpc_operand`, `struct powerpc_opcode`, operand flags, opcode feature bits, and helpers such as `PPC_OP` and `PPC_OPSHIFT_INV`. Kernel headers provide `ARRAY_SIZE` and basic types/macros; `nonstdio.h` indicates this is adapted to the kernel/xmon environment rather than generic binutils userspace.
- Integration role: `powerpc_opcodes[]` entries bind mnemonic, opcode, mask, supported CPU flags, excluded CPU flags, and operand list. Ordering matters because the disassembler prints the first matching entry, so synthetic/extended mnemonics must appear before generic base forms. The visible slice already covers immediate traps/comparisons, large families of branch aliases, VLE forms, Altivec/VSX/SPE/EFS instructions, cache/TLB ops, and many SPR-based system instructions.
- Risks: the operand index aliases are effectively ABI for the rest of the table, so reordering or inserting incorrectly can silently corrupt many opcode definitions. Several extractors intentionally set `*invalid = 1` (`extract_mbe`, `extract_nsi`, `extract_vlensi`) to prevent disassembly from preferring synthetic forms; changing that would alter printed mnemonics. BO/branch-hint handling is dialect-sensitive (`ISA_V2` vs pre-v2) and easy to misencode. Split-field helpers are dense bit-twiddling code with sign-extension edge cases. There is also a duplicated visible `#define XWC_MASK`, which is only safe while both definitions stay identical.
- Study notes: start with `powerpc_operands[]`; it explains almost all later operand lists. The opcode-16/19 branch sections are especially instructive because they show how fake operands (`BAT`, `BBA`, `RBS`, `XB6S`) and BO/BD helpers produce human-friendly mnemonics from the same base encodings. This chunk is only a partial view: `powerpc_opcodes[]` continues past the truncation point.

### Chunk 2: `chunk-fd475e1ff81f-00002-of-00002`

## `sources/bpf-next/arch/powerpc/xmon/ppc-opc.c`

This chunk is the data-heavy tail of the PowerPC opcode description file. It finishes `powerpc_opcodes[]`, then defines the complete `vle_opcodes[]` table for VLE encodings, and finally defines `powerpc_macros[]`, a macro-expansion table with `powerpc_num_opcodes`, `vle_num_opcodes`, and `powerpc_num_macros` as exported table sizes.

Important symbols and configuration:
- `powerpc_opcodes[]`: large static table of mnemonic-to-encoding mappings. Entries combine mnemonic text, encoding constructors like `X(...)`, `XO(...)`, `XRC(...)`, `XX1(...)`, `OP(...)`, masks like `X_MASK`/`XO_MASK`, architecture feature bits like `POWER9`, `PPC64`, `PPCHTM`, `PPCVSX3`, `PPCVLE`, and operand schemas like `{RT, RA0, RB}`.
- The visible tail is dense with ISA-extension coverage: HTM (`tbegin.`, `tend.`, `tabort*`, `treclaim.`), VSX/Altivec (`lxvx`, `xv*`, `xs*`, `xx*`), POWER9-specific ops (`darn`, `copy`, `paste.`, `modsd`, `msgsync`), VLE-enabled base instructions, and many alias mnemonics sharing encodings with architecture guards.
- `vle_opcodes[]`: separate table for short/embedded VLE mnemonics, including `se_*` compact forms and `e_*` extended forms. This table reuses the same record shape as the main opcode table, but relies on VLE-specific encoding helpers such as `C(...)`, `SE_R(...)`, `SCI8(...)`, `OPVUP(...)`, `EBD15(...)`, `BD8(...)`.
- `powerpc_macros[]`: assembler-only macro recipes, explicitly documented by the comment. Entries expand pseudo-ops like `extldi`, `extrwi`, `srwi`, `e_clrlwi` into canonical rotate/mask instructions using a mini expression language inside format strings.

Dependencies visible in the chunk:
- Type definitions: `struct powerpc_opcode`, `struct powerpc_macro`.
- Encoding/mask macros and operand tags defined elsewhere: `X`, `XO`, `XX3`, `DSO`, `XVA`, `RT`, `RA`, `RA0`, `BF`, `SH6`, `IMM20`, etc.
- Feature/CPU flags defined elsewhere: `PPC`, `PPCCOM`, `PWRCOM`, `POWER6/7/8/9`, `PPCVSX*`, `PPCVEC*`, `PPCA2`, `E500MC`, `CELL`, `PPCVLE`.
- `ARRAY_SIZE(...)` for published element counts.

Integration role:
- This chunk is a declarative ISA database. The three count constants make the tables iterable by external lookup/parse/format logic.
- The macro section is explicitly assembler-facing; the opcode tables are the shared source of truth for instruction recognition/formatting within whatever consumers this file provides.

Risks and maintenance concerns:
- Ordering matters: many mnemonics are duplicated with different masks/feature gates (`sync`, `eieio`, `slbmfev`, `lxvx`/`stxvx`, Power vs PPC aliases). A consumer that first-matches entries can change behavior if rows are reordered.
- Alias density is high: one encoding often has multiple names (`subfeo`/`sfeo`, `addo`/`caxo`, `lwz`/`l`, many VLE branch synonyms). Easy place for accidental drift between operand specs or feature masks.
- Feature combinatorics are fragile. Several entries use inclusion plus exclusion flags, so mistakes can silently expose an opcode on the wrong core family.
- Macro expressions intentionally encode edge-case arithmetic for shift/bitfield widths; the comment explains why `(-x ! 31) & (x | 31)`-style formulas are required. These strings are compact but non-obvious and easy to break during refactors.
- VLE and non-VLE forms coexist with overlapping semantic names; consumers must respect the right table and feature bits.

Study notes:
- Read this file as a schema, not algorithmic code: mnemonic, binary constructor, mask, allowed CPUs, excluded CPUs, operand template.
- Separate the three layers mentally:
  1. main ISA table (`powerpc_opcodes[]`)
  2. VLE-only table (`vle_opcodes[]`)
  3. pseudo-instruction rewrites (`powerpc_macros[]`)
- The macro comment is important context for the rotate/mask pseudo-ops; it documents the custom arithmetic semantics better than the entries themselves.
- For future research, the most useful missing context would be the definitions of the encoding macros, operand enums, and the lookup logic that resolves table ordering and feature filtering.
