# Research: sources/bpf-next/net/smc/smc_hs_bpf.h

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_hs_bpf.h`
Purpose: public declaration for the handshake-control BPF hook layer.

Important symbols/config:
- `smc_hs_ctrl_find_by_name` lookup contract explicitly requires caller-held `rcu_read_lock()`.
- `bpf_smc_hs_ctrl_init()` is conditionally compiled behind `CONFIG_SMC_HS_CTRL_BPF`.

Dependencies/integration:
- Minimal header tying generic SMC code to optional BPF handshake control support through `net/smc.h`.

Risks:
- No unregister/exported mutation API here; callers only get lookup and init.
- The include guard name `__SMC_HS_CTRL` is nonstandard but functional.

Study notes:
- Small file, but its RCU precondition is easy to miss.
