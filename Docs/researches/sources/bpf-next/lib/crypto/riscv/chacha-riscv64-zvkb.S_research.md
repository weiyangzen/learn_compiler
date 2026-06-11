# Research: sources/bpf-next/lib/crypto/riscv/chacha-riscv64-zvkb.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/chacha-riscv64-zvkb.S`
RISC-V vector ChaCha implementation `chacha_zvkb` processing a variable number of 64-byte blocks with `vsetvli`, segmented loads/stores, and vectorized quarter rounds over `v0-v31`. It depends on Zvkb rotates and vector memory ops; study should focus on how `VL` controls per-iteration batching and how only `state->x[12]` is written back, with risk around partial-tail handling delegated to the C wrapper.
