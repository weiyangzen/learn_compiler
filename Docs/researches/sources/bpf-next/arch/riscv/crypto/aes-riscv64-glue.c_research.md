# Research: sources/bpf-next/arch/riscv/crypto/aes-riscv64-glue.c

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-glue.c`
Purpose: Linux crypto API glue for RISC-V vector-AES implementations of ECB/CBC/CTS/CTR/XTS.

Important symbols/configuration: `riscv64_aes_setkey()` deliberately reuses generic `aes_expandkey()`; per-mode wrappers use `skcipher_walk_virt()` and bracket assembly calls with `kernel_vector_begin()/end()`. XTS has custom context `struct riscv64_aes_xts_ctx` and runtime support check `riscv64_aes_xts_supported()`.

Dependencies/integration: depends on vector/SIMD availability, crypto skcipher walk helpers, generic AES/XTS helpers, and assembly entry points exported by the `.S` files. Module init registers algorithms only when runtime ISA probes pass (`ZVKNED`, `ZVKB`, `ZVBB`, `ZVKG`, `vlen >= 128`, plus XTS `< 2048`).

Risks: scatterlist walking and ciphertext-stealing fallback logic are subtle; CTR has explicit 32-bit counter overflow split logic; XTS supports incremental calls but handles tail blocks specially. Runtime registration can differ from build-time inclusion.

Study notes: this is the control-plane file; use it to understand algorithm names, priorities, crypto API contracts, and the exact circumstances each assembly backend is used.
