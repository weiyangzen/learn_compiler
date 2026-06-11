# Research: sources/bpf-next/drivers/crypto/loongson/Kconfig

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/loongson/Kconfig`
- Purpose: exposes the Loongson RNG driver as `CRYPTO_DEV_LOONGSON_RNG`.
- Important configuration: tristate, depends on `MFD_LOONGSON_SE`.
- Integration role: enables the platform RNG driver only when the Loongson security-engine MFD is present.
