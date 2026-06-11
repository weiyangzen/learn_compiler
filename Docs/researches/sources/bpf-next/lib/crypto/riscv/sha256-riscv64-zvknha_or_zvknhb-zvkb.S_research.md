# Research: sources/bpf-next/lib/crypto/riscv/sha256-riscv64-zvknha_or_zvknhb-zvkb.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/riscv/sha256-riscv64-zvknha_or_zvknhb-zvkb.S`
RISC-V vector SHA-256 transform using `vsha2cl/vsha2ch/vsha2ms`, preloaded constants `K256`, and 4-round/16-round macros that pipeline message scheduling through `W0-W3`. It depends on either `Zvknha` or `Zvknhb` plus `Zvkb`; risks are mainly state-lane ordering (`{f,e,b,a}` / `{h,g,d,c}` index loads), endian swaps, and the correctness of the `vmerge`-based schedule update.
