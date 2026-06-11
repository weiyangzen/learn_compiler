# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl-inval.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bf16_vl-inval.s`
Purpose: negative BF16 VL test using x86-64 registers/addressing inside the i386 suite. Important config/symbols: illegal `%rbp/%r14/%rcx` AT&T operands and Intel `[rcx]` forms. Dependencies/integration: likely ensures 32-bit mode rejects these address forms and/or specific disp8 interpretations. Risks/study notes: this is a mode-validity test more than a BF16 semantics test.
