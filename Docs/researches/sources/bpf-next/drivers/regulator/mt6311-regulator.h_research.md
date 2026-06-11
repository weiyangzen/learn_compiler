# Research: sources/bpf-next/drivers/regulator/mt6311-regulator.h

Source group: `group-003127-87b8321f3f3f`
Grouped report: `Docs/researches/groups/group-003127-87b8321f3f3f_research.md`

## `sources/bpf-next/drivers/regulator/mt6311-regulator.h`
- Purpose: private MT6311 register and bit-mask definitions used by the regulator driver.
- Important symbols/config: register addresses cover the VDVFS block, LDO block, interrupt block, and frequency meter; masks define enable/voltage selection bits for `VDVFS11` and the `VBIASN` LDO.
- Dependencies/integration: only used by `mt6311-regulator.c`.
- Risks/study notes: this header mostly documents the chip’s register ABI; it is useful when checking that descriptor macros point at the intended control and monitor registers.
