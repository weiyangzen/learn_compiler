# Research: sources/bpf-next/lib/crypto/s390/chacha-s390.S

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/chacha-s390.S`
- Purpose: s390 vector-accelerated ChaCha20 assembly, exporting `chacha20_vx_4x()` for 4 blocks and `chacha20_vx()` for larger streams.
- Important symbols: local `sigma` table holds constants, counter increments, byte-swap permutation, and pre-smashed sigma words; both functions use vector registers heavily and end with `BR_EX %r14`.
- Dependencies/integration: kernel assembly helpers from `<linux/linkage.h>`, `<asm/nospec-insn.h>`, `<asm/fpu-insn.h>`; called from the C wrapper in `chacha.h` while the caller manages vector/FPU state.
- Risks: hard-coded 20 rounds only; `chacha20_vx()` rejects `<= 64` byte inputs via C wrapper; tail paths spill keystream to stack and byte-copy remainder; counter progression is manual and easy to audit incorrectly.
- Study notes: `chacha20_vx_4x()` computes four blocks, transposes lanes, byte-permutes to output order, XORs with input, then handles partial blocks; `chacha20_vx()` processes 6 blocks per outer loop and falls back to the 4x entry for short lengths.
