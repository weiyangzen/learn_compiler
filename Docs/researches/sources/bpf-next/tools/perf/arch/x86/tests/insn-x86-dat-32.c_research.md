# Research: sources/bpf-next/tools/perf/arch/x86/tests/insn-x86-dat-32.c

Source group: `group-004437-09b7ec356690`
Grouped report: `Docs/researches/groups/group-004437-09b7ec356690_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/insn-x86-dat-32.c`

Generated test data for x86 instruction decoding in 32-bit mode. The header states it is produced by `gen-insn-x86-dat.sh` and `gen-insn-x86-dat.awk` from `insn-x86-dat-src.c`, and included by `insn-x86.c`, so this file is a compiled-in corpus rather than handwritten logic.

Visible structure is a long sequence of table initializers. Each entry appears to contain: raw opcode bytes, encoded length, a displacement/relative value, two classification strings, and a canonical disassembly string. That is especially clear in control-flow rows like `call`/`jmp`/`ret`, where the string fields carry tags such as `"call"` + `"indirect"` or `"jcc"` + `"conditional"`, while most ordinary instructions leave those fields empty.

Coverage is the main point of the file. The corpus spans legacy x86, MMX/SSE, VEX, EVEX/AVX-512, mask-register ops, BF16/FP16, MPX (`bnd*`), CET/notrack/endbr/shadow-stack instructions, SHA/SM3/SM4/AES/Key Locker, gather/scatter, cache-management ops, and recent system instructions. The heavy use of `%eax/%ecx/%ebp` addressing forms, address-size prefixes, broadcasts, masking, zeroing, SAE/rounding modifiers, and memory/index combinations makes this useful as a decoder edge-case matrix, not just an opcode list.

Dependencies and integration role are explicit and narrow: generation scripts produce the data, and `insn-x86.c` consumes it. In practice this means updates should happen at the generator/source level, not here. The file is ABI/tooling-relevant because it locks expected byte-to-text/control-flow interpretations for perf’s x86 instruction handling.

Risks and study notes:
- Hand edits are unsafe; regeneration would overwrite them.
- There are many repeated or near-duplicate rows. Some are likely intentional coverage for aliases, operand-size variants, or parser regressions, so “deduping” by inspection would be risky.
- Because this is only the generated 32-bit dataset, semantics of the table type and exact consumer behavior are not visible here; treat field meanings beyond the obvious as inferred from the initializer pattern.
- For study, scan by feature clusters: `bound` and conditional moves early on, AVX-512 mask ops, MPX/CET control-flow forms, SHA/crypto blocks, then FP16/BF16/complex-half instructions near the end. This gives a good map of what the decoder test suite considers historically fragile or newly added.
