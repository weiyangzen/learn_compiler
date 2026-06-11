# Research: sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.h

Source group: `group-002635-538f91e4b750`
Grouped report: `Docs/researches/groups/group-002635-538f91e4b750_research.md`

## `sources/bpf-next/drivers/net/ethernet/seeq/sgiseeq.h`
Purpose: low-level register-bank layout and command/status bit definitions for the SGI Seeq8003 driver.

- Important symbols/config: `struct sgiseeq_regs` unioned register banks, receive/transmit status/command bits (`SEEQ_RSTAT_*`, `SEEQ_RCMD_*`, `SEEQ_TSTAT_*`, `SEEQ_TCMD_*`), and control bits (`SEEQ_CTRL_*`).
- Dependencies: consumed by `sgiseeq.c` and SGI platform headers.
- Integration role: hardware ABI description for Seeq register programming and status interpretation.
- Visible risks: mostly raw constant definitions; the unioned register view assumes exact hardware layout and endianness. The `multicase_high` member name appears misspelled, which is harmless but noisy.
- Study notes: the file also includes HPC timing/control bit definitions, but `sgiseeq.c` mostly uses hardcoded composite values for `pconfig`/`dconfig`.
