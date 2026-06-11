# Research: sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvbb-zvkg.S

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/crypto/aes-riscv64-zvkned-zvbb-zvkg.S`
Purpose: vectorized AES-XTS encrypt/decrypt backend using `Zvkned` plus `Zvbb`/`Zvkg`.

Important symbols/configuration: `xts_init` precomputes tweak sequences via `vgmul` in bit-reversed representation; `load_x`; `__aes_xts_crypt` handles main loop plus ciphertext stealing; exported `aes_xts_encrypt_zvkned_zvbb_zvkg` and decrypt counterpart.

Dependencies/integration: uses `aes-macros.S`; assumes VLEN `>=128 && <2048`; input `tweak` already contains encrypted IV from glue code, and is updated for incremental processing.

Risks: implementation depends on GHASH-field multiplication with per-byte bit reversal, fixed vector register conventions, and explicit handling of RISC-V vector `vl` behavior to keep tweak multipliers valid. The `<2048` limit is enforced in C because `1 << N` logic uses 64-bit intermediates.

Study notes: this is the most complex AES backend here; the comments around tweak generation and `vl` stabilization are the key design points.
