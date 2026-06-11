# Research: sources/bpf-next/lib/crypto/powerpc/aes-spe-regs.h

Source group: `group-003962-79330a8b2b0f`
Grouped report: `Docs/researches/groups/group-003962-79330a8b2b0f_research.md`

## `sources/bpf-next/lib/crypto/powerpc/aes-spe-regs.h`
Purpose: shared symbolic register map for the PPC SPE AES assembly files. Important symbols: aliases like `rKP`, `rRR`, `rD0`..`rD3`, `rW0`..`rW7`, IV registers `rI0`..`rI3`, and tweak registers `rG0`..`rG3`. Dependencies/integration: included by both core and mode assembly to keep calling conventions aligned. Risks/study notes: some aliases intentionally overlap ABI registers with semantic roles, so misreading one assembly file without this map is easy.
