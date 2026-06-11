# Research: sources/bpf-next/lib/crypto/riscv/chacha.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/chacha.h`
Dispatch wrapper for RISC-V ChaCha using static key `use_zvkb`, `crypto_simd_usable()`, and `kernel_vector_begin/end()`. It processes full blocks with `chacha_zvkb()` and handles a tail by copying into a stack `block_buffer`; risk is low but includes stack-buffer correctness and ensuring the state counter advances exactly once for tail processing.
