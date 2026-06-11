# Research: sources/bpf-next/drivers/mfd/smpro-core.c

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/smpro-core.c`
**Purpose:** Ampere SMPro I2C core exposing a big-endian 8-bit-register/16-bit-value regmap and three fixed children. **Key symbols:** custom `regmap_bus` (`smpro_core_read/write`), manufacturer probe via `MANUFACTURER_ID_REG`, child list `smpro_devs`. **Dependencies/integration:** uses low-level I2C transfer format where reads send register plus requested length, then receive data; children are `smpro-hwmon`, `smpro-errmon`, and `smpro-misc`. **Risks/study notes:** `readable_noinc_reg` marks specific error-data registers as no-increment, so bulk/stream semantics matter; probe hard-fails if match data is absent or manufacturer ID mismatches.
