# Research: sources/bpf-next/drivers/media/dvb-frontends/stv6110x_priv.h

Source group: `group-002126-42088bdf88bc`
Grouped report: `Docs/researches/groups/group-002126-42088bdf88bc_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv6110x_priv.h`
- Private support header for the STV6110x driver.
- Defines logging levels and the `dprintk` macro, bitfield helpers (`STV6110x_SETFIELD`, `STV6110x_GETFIELD`), frequency/divider helper macros (`R_DIV`, `REFCLOCK_kHz`, `REFCLOCK_MHz`), retry count `TRIALS`, and `struct stv6110x_state`.
- Integration role: centralizes state layout and register-field manipulation used by `stv6110x.c`.
- Risks: `REFCLOCK_*` macros capture the local identifier `stv6110x`, so they are context-sensitive; `dprintk` severity comparisons are unconventional and easy to misread.
- Study note: the field macros depend on matching `OFFST_`/`WIDTH_` definitions from `stv6110x_reg.h`, so those files must stay in lockstep.
