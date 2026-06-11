# Research: sources/bpf-next/drivers/mfd/mt6360-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mt6360-core.c`
- MT6360 multi-function I2C core with multi-slave regmap: creates dummy clients for TCPC/PMIC/LDO slaves, uses a custom regmap bus to encode banked 16-bit addresses and CRC-protected PMIC/LDO accesses, verifies vendor/revision, installs a large regmap IRQ chip, and registers ADC/charger/LED/regulator/TCPC children with IRQ resources.
- Important symbols are the bank/address encoding helpers, CRC layout constants, and the dense `mt6360_irqs[]` table that defines the ABI between parent and children. Risks/study notes: PMIC/LDO accesses are limited to 4-byte raw transfers, each regmap IO allocates temporary buffers, and CRC mismatch handling converts bus reads into `-EIO`.
