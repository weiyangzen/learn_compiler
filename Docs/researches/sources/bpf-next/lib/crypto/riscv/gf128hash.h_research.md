# Research: sources/bpf-next/lib/crypto/riscv/gf128hash.h

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/gf128hash.h`
RISC-V GHASH arch glue that stores both POLYVAL (`key->h`) and raw GHASH (`key->h_raw`) key formats, then dispatches block processing to `ghash_zvkg()` when `have_zvkg` and SIMD are available. Integration risk is chiefly representation conversion correctness between GHASH and POLYVAL plus secure temporary handling of `ghash_acc`.
