# Research: sources/bpf-next/include/linux/regulator/mt6363-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/mt6363-regulator.h`
Purpose: large MediaTek MT6363 silicon definition header for regulator driver implementation. It provides register addresses, bit positions, and masks for buck/LDO enable, low-power mode, voltage selectors, FCCM, watchdog debug, protection, and ISINK control.

Important symbols/config: hundreds of `MT6363_RG_*` / `MT6363_*_ADDR` / `*_MASK` / `*_BIT` macros; includes `<linux/bits.h>` for `GENMASK`. This file is ABI/binary-tooling relevant because it codifies the raw register map the driver will emit.

Dependencies/integration: intended for a regmap-backed driver or similar low-level PMIC access layer. The presence of SSHUB-specific enable/VOSEL registers and separate VOCAL/VOSEL fields suggests complex domain-specific control paths.

Risks/study notes: this header is pure hardware map, so correctness hinges on exact macro values. It is best studied alongside the driver’s descriptor tables and regmap update calls.
