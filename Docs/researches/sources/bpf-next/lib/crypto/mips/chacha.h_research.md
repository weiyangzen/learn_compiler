# Research: sources/bpf-next/lib/crypto/mips/chacha.h

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/mips/chacha.h`
- Purpose: arch header declaring MIPS ChaCha/HChaCha assembly entry points.
- Important symbols/config: `asmlinkage void chacha_crypt_arch(...)` and `hchacha_block_arch(...)`.
- Dependencies/integration: included by `chacha.c` when the MIPS arch implementation is selected.
- Risks/study notes: interface contract is thin but strict; argument ordering and state layout must stay synchronized with the assembly.
