# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_tas.h

Source group: `group-002377-e4315d631945`
Grouped report: `Docs/researches/groups/group-002377-e4315d631945_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_tas.h`
- Purpose: public TAS interface/feature gate. It defines TAS state, stored offload/gating data, and exported helpers, while providing stub fallbacks when `CONFIG_NET_DSA_SJA1105_TAS` is disabled.
- Important symbols: `SJA1105_TAS_MAX_DELTA`, enums `sja1105_tas_state` and `sja1105_ptp_op`, `struct sja1105_gate_entry`, `struct sja1105_gating_config`, `struct sja1105_tas_data`, and the exported setup/runtime hooks.
- Dependencies/integration: tied to `net/pkt_sched.h`, workqueues, and the private driver state. Higher-level VL code calls `sja1105_gating_check_conflicts()` and `sja1105_init_scheduling()`.
- Risks: the disabled-feature stubs deliberately return failure or inert behavior; visible callers must tolerate that. The stub signature for `sja1105_gating_check_conflicts()` uses `struct dsa_switch *` instead of `struct sja1105_private *`, which is a notable compile-time/API asymmetry in this header branch.
- Study notes: this file is mostly compile-time plumbing; the real behavior lives in `sja1105_tas.c`.
