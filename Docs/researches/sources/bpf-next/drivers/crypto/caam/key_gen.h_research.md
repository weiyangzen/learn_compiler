# Research: sources/bpf-next/drivers/crypto/caam/key_gen.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/key_gen.h`
- Purpose: declarations and small inline helpers for split-key generation.
- Important symbols: `split_key_len()` maps MDHA hash selector subtypes to pad lengths, `split_key_pad_len()` aligns to 16 bytes, `struct split_key_result` packages completion state, and function prototypes expose the async callback and generator.
- Dependencies: `OP_ALG_ALGSEL_*` constants and `ALIGN`.
- Integration role: consumed by `key_gen.c` and higher-level code that prepares `struct alginfo`.
- Risks: `split_key_len()` assumes the hash selector index maps cleanly into the local `mdpadlen[]` table; invalid selectors would index unpredictably if not validated earlier.
- Study notes: the sizing logic is tiny but security-relevant because callers must allocate enough room for padded split keys.
