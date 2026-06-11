# Research: sources/bpf-next/drivers/crypto/qce/Makefile

Source group: `group-001248-43cfdefd9ef5`
Grouped report: `Docs/researches/groups/group-001248-43cfdefd9ef5_research.md`

## `sources/bpf-next/drivers/crypto/qce/Makefile`
- Purpose: build composition for Qualcomm Crypto Engine driver objects.
- Important configuration: always builds `core.o`, `common.o`, and `dma.o` into `qcrypto.o`; conditionally adds `sha.o`, `skcipher.o`, and `aead.o` under their respective Kconfig symbols.
- Integration role: reflects the modular split between transport/core logic and algorithm-specific frontends.
- Risks/study notes: feature coverage in the final module is Kconfig-driven; source readers should map missing runtime behavior to these compile-time switches first.
