# Research: sources/bpf-next/drivers/net/fddi/skfp/smtdef.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/smtdef.c`
- Purpose: Defines default SMT/CMT timing/MIB values and reset-time initialization for `struct s_smc`.
- Important symbols/config: timing macros `TTMS/TTS/TTUS`, many `DEFAULT_*` constants, `smt_reset_defaults`, `smt_init_mib`, `smt_set_mac_opvalues`, `smt_fixup_mib`, `set_min_max`. Optional `ESS`, `SBA`, `TAG_MODE`, `SLIM_SMT` blocks extend initialization.
- Dependencies: Relies on `struct s_smc`, FDDI MIB layouts, `smt_get_time`, `smt_init_sba`, and `AIX_EVENT`.
- Integration role: Called during driver init/reset to repopulate configuration defaults before `init_smt()` starts the state machines.
- Risks:
  - `level == 0` does a broad `memset` across most of `struct s_smc`, preserving only OS/HW prefixes; this assumes exact structure layout and is brittle.
  - Several operational timer/MAC values are stored as negated “BCLK” quantities; callers must respect that encoding.
  - OEM/user data and ESS/SBA defaults are compile-time controlled, so behavior can vary substantially by build.
- Study notes: This file is the baseline for all later SMT behavior; compare `level 0` versus nonzero resets to understand what state survives adapter reopen/reset.
