# Research: sources/bpf-next/drivers/crypto/intel/Makefile

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/Makefile`
Purpose: build-system aggregator for Intel crypto drivers.

Important symbols/configuration:
- Always descends into `keembay/` and `ixp4xx/`.
- Conditionally builds `qat/` under `CONFIG_CRYPTO_DEV_QAT`.
- Conditionally builds `iaa/` under `CONFIG_CRYPTO_DEV_IAA_CRYPTO`.

Dependencies:
- Kbuild config symbols.

Integration role:
- Connects Kconfig selections to subdirectory builds.

Risks:
- None beyond normal config/build coupling.

Study notes:
- IAA is not unconditional; it depends on its own config symbol.
