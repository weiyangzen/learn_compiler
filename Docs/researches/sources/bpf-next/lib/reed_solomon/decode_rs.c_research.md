# Research: sources/bpf-next/lib/reed_solomon/decode_rs.c

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/reed_solomon/decode_rs.c`
- Purpose: generic included-body implementation of Reed-Solomon decoding and correction, shared by 8-bit and 16-bit wrappers.
- Important symbols/steps: syndrome formation, optional caller-provided syndrome fast path, erasure locator initialization, Berlekamp-Massey (`lambda`, `b`, `t`), Chien search (`root`, `loc`), evaluator polynomial `omega`, Forney-style magnitude calculation, and syndrome recheck.
- Dependencies: expects surrounding wrapper locals such as `rsc`, `data`, `par`, `len`, `s`, `no_eras`, `eras_pos`, `invmsk`, `corr`; uses codec tables `alpha_to/index_of`, `rs_modnn()`, and decoder workspace buffers in `rsc->buffers`.
- Integration role: core decoder engine included into `decode_rs8()` and `decode_rs16()`.
- Risks: wrapper-level serialization is required because buffers live in `rs_control`; multiple early `-EBADMSG` exits represent distinct uncorrectable conditions, including impossible locations and syndrome mismatch after computed correction.
- Study notes: if `corr && eras_pos` are provided, the function emits a correction pattern instead of mutating the codeword in place; otherwise it patches `data`/`par` directly.
