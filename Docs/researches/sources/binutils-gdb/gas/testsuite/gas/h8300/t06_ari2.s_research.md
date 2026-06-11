# Research: sources/binutils-gdb/gas/testsuite/gas/h8300/t06_ari2.s

Source group: `group-000225-832078e9c651`
Grouped report: `Docs/researches/groups/group-000225-832078e9c651_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/h8300/t06_ari2.s`
- Purpose: compact encoding suite for secondary arithmetic instructions: `addx`, `subx`, `inc`, `dec`, `adds`, `subs`, `daa`, `das`, signed/unsigned multiply and divide families, and their width variants.
- Important symbols/configuration: `.h8300sx` enables instructions beyond the base core; `_start` anchors the sequence. The file mixes immediate, register, simple indirect, and a small set of auto-decrement forms instead of the exhaustive matrix used in other files. Notable symbols are the extended arithmetic mnemonics (`addx/subx`, `mulxu/mulxs`, `divxu/divxs`, `mulu/muls/divu/divs`) and the unusual spellings `mulu/u.l` and `muls/u.l`.
- Dependencies: depends on GAS recognizing carry/extend arithmetic, packed-decimal adjust instructions, and multiply/divide immediate nibble forms like `#0xf:4`. It also depends on backend opcode selection for signed vs unsigned variants and 16-bit vs 32-bit result/register forms.
- Integration role: targeted regression coverage for instruction families that are less uniform than plain ALU ops and therefore more likely to have bespoke parser or opcode-table entries.
- Risks: coverage is selective rather than exhaustive, so edge addressing combinations are intentionally absent. The mnemonic variants with slash notation are especially parser-sensitive and therefore easy to regress. Because expected encodings are short and dense, a single nibble error can be hard to spot during review.
- Study notes: this file is best read as a feature sampler rather than an addressing-mode matrix. It highlights which instructions support only register/simple-memory forms, which ones accept immediate nibble literals, and where the H8/300SX encoding space introduces prefixed long-form opcodes.
