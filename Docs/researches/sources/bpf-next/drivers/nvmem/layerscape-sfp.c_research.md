# Research: sources/bpf-next/drivers/nvmem/layerscape-sfp.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layerscape-sfp.c`
Purpose: read-only Layerscape SFP eFuse provider using regmap MMIO and endian-aware access.

Important symbols: `layerscape_sfp_read()` bulk-reads from `LAYERSCAPE_SFP_OTP_OFFSET`; SoC data selects total size and `REGMAP_ENDIAN_BIG` vs `REGMAP_ENDIAN_LITTLE`.

Dependencies/integration: OF platform driver, regmap, NVMEM provider named `fsl-sfp`.

Risks/study notes: assumes 32-bit aligned accesses (`word_size = stride = 4`). Endianness is platform-specific and driven entirely by match data.
