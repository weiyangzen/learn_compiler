# Research: sources/bpf-next/lib/crypto/riscv/ghash-riscv64-zvkg.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/ghash-riscv64-zvkg.S`
Minimal Zvkg-based GHASH core `ghash_zvkg` that loads accumulator/key, iterates over 16-byte blocks with `vghsh.vv`, and stores the updated accumulator. It depends on VLEN>=128 and caller-guaranteed `nblocks > 0`; the main study note is its intentionally tiny surface area, which pushes all format/policy work into the C wrapper.
