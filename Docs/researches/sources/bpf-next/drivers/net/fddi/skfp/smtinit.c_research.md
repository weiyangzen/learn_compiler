# Research: sources/bpf-next/drivers/net/fddi/skfp/smtinit.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/smtinit.c`
- Purpose: Central SMT subsystem bootstrap.
- Important symbols/config: `init_smt`, `set_oem_spec_val`, global `debug` under `DEBUG && !DEBUG_BRD`, `OEMID` macro handling `MULT_OEM`.
- Dependencies: Calls many external init/state-machine functions: `init_fddi_driver`, `smt_set_mac_opvalues`, `ev_init`, `smt_init_evc`, `smt_timer_init`, `smt_agent_init`, `pcm_init`, `ecm_init`, `cfm_init`, `rmt_init`, and `PNMI_INIT`.
- Integration role: Converts a reset/default-populated `s_smc` into a live station by wiring MIB pointers, applying OEM policy, initializing hardware, and kicking all control state machines.
- Risks:
  - Assumes `smc->mib.p[]` and `smc->y[]` stay layout-compatible; pointer initialization happens here rather than in the MIB reset code.
  - OEM-specific behavior is minimal and hardcoded; only IBM currently changes connection policy.
- Study notes: The startup order matters: hardware init precedes event/timer/state-machine activation, then each machine is stepped once, then the SMT agent timer is armed.
