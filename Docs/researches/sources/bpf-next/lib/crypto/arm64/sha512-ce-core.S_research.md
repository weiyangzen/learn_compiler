# Research: sources/bpf-next/lib/crypto/arm64/sha512-ce-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha512-ce-core.S`
- Purpose: arm64 SHA-384/SHA-512 transform using ARMv8 SHA-512 instructions.
- Important symbols: `.Lsha512_rcon`; `dround` macro; exported `sha512_ce_transform`.
- Dependencies/config: uses `.arch armv8-a+sha3` because assemblers gate SHA-512 mnemonics under the “sha3” feature name; processes 64-bit words in vector registers.
- Integration role: accelerated SHA-512 backend selected by `sha512.h`.
- Risks: assembler feature naming is explicitly non-intuitive and toolchain-sensitive. The round macro pipelines message schedule updates and state transitions tightly, so small edits are risky.
- Study notes: the long comment about `.arch ... +sha3` is operationally important; it explains a build-time portability trap, not algorithm behavior.
