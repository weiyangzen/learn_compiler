# Research: sources/bpf-next/lib/crypto/powerpc/chacha-p10le-8x.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/chacha-p10le-8x.S`
POWER10 little-endian ChaCha20 assembly processing 8 blocks in parallel, with `QT_loop_8x`, `QT_loop_4x`, `TP_4x`, `Add_state`, and `Write_256` macros plus `chacha_p10le_8x`. It depends on VSX/VMX save-restore, TOC-loaded permutation constants `permx`, and the caller supplying `state/dst/src/len/nrounds`; main risks are heavy register pressure, nontrivial block/counter choreography, and correctness sensitivity around transpose/writeback paths and the 8x-to-4x fallback split.
