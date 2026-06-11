# Research: sources/bpf-next/lib/crypto/arm/chacha-scalar-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/chacha-scalar-core.S`
Scalar ARM ChaCha/HChaCha backend with `_chacha_permute`, `chacha_doarm`, and `hchacha_block_arm`. It uses register-rotation bookkeeping (`brot`, `drot`) and stack spilling of `(x8,x9)` / `(x10,x11)` to fit the state into available ARM registers; `chacha_doarm` handles both aligned fast-path XOR and a slow path that materializes keystream to the stack for short or unaligned buffers. Dependencies are ARM assembler helpers and the `struct chacha_state` layout. Main risks are the dense control flow around the slow path and counter update, but the structure is explicit: permute, add original state, XOR, advance counter, repeat.
