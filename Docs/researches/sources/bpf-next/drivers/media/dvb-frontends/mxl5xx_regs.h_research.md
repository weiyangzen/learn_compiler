# Research: sources/bpf-next/drivers/media/dvb-frontends/mxl5xx_regs.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mxl5xx_regs.h`
Pure register map header for Hydra chips: reset/clock control, firmware/version registers, demod/tuner status address ranges, TS/XPT blocks, and helper macros like `HYDRA_DMD_STATUS_OFFSET()` and `HYDRA_DEMOD_STATUS_LOCK/UNLOCK`. It is the address dictionary behind nearly every register access in `mxl5xx.c`, especially firmware boot, status reads, and TS routing. Integration role is low-level ABI documentation rather than logic. Risks are duplicated defines (`HYDRA_HEAR_BEAT` appears twice), heavy reliance on raw addresses, and macro-based lock/unlock that expands to register writes with little type safety.
