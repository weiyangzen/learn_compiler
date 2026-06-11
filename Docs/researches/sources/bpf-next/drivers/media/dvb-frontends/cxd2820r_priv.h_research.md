# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_priv.h

Source group: `group-002108-c9e582544a63`
Grouped report: `Docs/researches/groups/group-002108-c9e582544a63_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2820r_priv.h`
- Purpose: private shared definitions/prototypes for CXD2820R mode modules.
- Important symbols: `cxd2820r_priv` stores two I2C clients/regmaps, frontend state, GPIO cache, BER accumulators, and `delivery_system/last_tune_failed`.
- Dependencies: pulls in DVB, `int_log`, regmap, math64, and optional GPIO support.
- Integration role: shared contract between `core`, `t`, `t2`, and `c` implementations.
- Risks/study notes: the header declares `cxd2820r_wr_regs()` twice, suggesting a cleanup issue; several prototypes (`wr_reg_mask`, `rd_regs`, etc.) are declared here but not shown in the provided code subset.
