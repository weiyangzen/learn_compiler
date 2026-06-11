# Research: sources/bpf-next/include/crypto/aria.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/aria.h`
Purpose: ARIA block cipher context, tables, and core round/key helper declarations. Key symbols/config: key/block-size macros, `aria_ctx`, large static S-box/transform tables (`s1`, `s2`, `x1`, `x2`), inline diffusion/key-add helpers, `aria_gsrk()`, and top-level `aria_encrypt()`, `aria_decrypt()`, `aria_set_key()`. Dependencies/integration: includes `crypto/algapi.h`, module/init headers, byte order, and errno; the header exposes much of the algorithm’s constant data and round structure directly. Risks/study notes: because the tables are `static const` in the header, each translation unit including it gets its own copies; the inline helpers make the round function readable for study but also couple code generation to include sites.
