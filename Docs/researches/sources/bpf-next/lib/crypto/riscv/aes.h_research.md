# Research: sources/bpf-next/lib/crypto/riscv/aes.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/aes.h`
RISC-V AES dispatch layer, exposing Zvkned encrypt/decrypt, always using generic key expansion, and selecting accelerated block ops when `have_zvkned` and `may_use_simd()` are true. Important detail: decrypt fast path consumes normal round keys while generic fallback uses inverse round keys, so both key schedules must remain available.
