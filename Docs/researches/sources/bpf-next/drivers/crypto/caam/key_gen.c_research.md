# Research: sources/bpf-next/drivers/crypto/caam/key_gen.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/key_gen.c`
- Purpose: submits CAAM jobs to derive MDHA split HMAC keys (ipad/opad form) from an input key.
- Important symbols: `split_key_done()` completion callback translates JR status via `caam_jr_strstatus()`. `gen_split_key()` computes target lengths using `split_key_len()`/`split_key_pad_len()`, copies input into output, DMA-maps the working buffer bidirectionally, emits a small job descriptor, waits for completion, and leaves the derived key in-place.
- Dependencies: JR transport, error decoding, descriptor constructors, and hash-specific sizing from `key_gen.h`.
- Integration role: helper utility for higher-level CAAM auth/HMAC implementations that need hardware-produced split keys.
- Risks: output buffer is reused as both source and destination and must be large enough for the padded split key; `max_keylen` is the caller’s only guard. Descriptor allocation size is manual (`6` commands plus `2` pointers), so future descriptor edits require careful resizing.
- Study notes: the inline descriptor trace in the comment is useful for correlating the emitted helper calls with raw CAAM words.
