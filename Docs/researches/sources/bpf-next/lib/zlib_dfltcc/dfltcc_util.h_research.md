# Research: sources/bpf-next/lib/zlib_dfltcc/dfltcc_util.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zlib_dfltcc/dfltcc_util.h`
- Low-level DFLTCC utility layer: wraps the s390 instruction in inline asm, defines condition codes and function IDs, unpoisons buffers for KMSAN, and provides bit/parameter helpers.
- Important symbols are `dfltcc()`, `dfltcc_cc`, `is_bit_set()`, `turn_bit_off()`, and `dfltcc_are_params_ok()`; dependencies include `dfltcc.h`, KMSAN headers, and `linux/zutil.h`.
- Risk/study notes: this is the architecture boundary; the inline asm register contract, KMSAN unpoison ranges, and special-case parameter validation are the most ABI-sensitive pieces in the DFLTCC code.
