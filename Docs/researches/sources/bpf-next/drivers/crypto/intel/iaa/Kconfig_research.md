# Research: sources/bpf-next/drivers/crypto/intel/iaa/Kconfig

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/Kconfig`
Purpose: configuration surface for the Intel IAA compression crypto driver.

Important symbols/configuration:
- `CRYPTO_DEV_IAA_CRYPTO`: tristate driver enable; depends on `CRYPTO_DEFLATE` and `INTEL_IDXD`.
- `CRYPTO_DEV_IAA_CRYPTO_STATS`: optional stats/debug support gated by the main driver symbol.

Dependencies:
- The driver is coupled to both the crypto deflate API and Intel `idxd` support.

Integration role:
- Controls whether the IAA acomp driver and its optional stats object are built.

Risks:
- Stats are opt-in; code using stats helpers must tolerate them being compiled out via Kbuild composition.

Study notes:
- The help text makes clear this is a compression/decompression accelerator exposed through the crypto API, not a general cipher/hash engine.
