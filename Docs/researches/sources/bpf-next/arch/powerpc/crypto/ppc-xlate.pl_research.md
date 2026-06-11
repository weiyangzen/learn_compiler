# Research: sources/bpf-next/arch/powerpc/crypto/ppc-xlate.pl

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/crypto/ppc-xlate.pl`
Purpose: Generic PowerPC perlasm “distiller” translating pseudo-assembly into assembler-flavor-specific source.

Important symbols/configuration: Closures for directives/opcodes like `$globl`, `$text`, `$size`, `$quad`, `$cmplw`, `$mtspr`, `$mfspr`; synthetic helpers for VSX and crypto instructions (`lvx_u`, `stvx_u`, `vcipher`, `vpmsumd`, etc.). `linux.*64le` enables `.abiversion 2` and suppresses real `vrsave` access.

Dependencies: Input is text from generator scripts; outputs to a named file. Uses regex-based parsing, not a full assembler grammar.

Integration role: Central portability layer letting one Perl source target Linux/AIX/OSX assemblers and old GNU as limitations.

Risks: Regex rewriting is brittle; opcode emission depends on exact mnemonic spelling and operand formatting; special-casing `vrsave` for `linux-ppc64le` silently converts SPR ops into no-ops/value `-1`, which matters for correctness reviews.

Study notes: Understand this before reading generated crypto Perl, because pseudo-mnemonics and directives are resolved here.
