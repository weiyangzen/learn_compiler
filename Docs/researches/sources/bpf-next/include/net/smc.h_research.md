# Research: sources/bpf-next/include/net/smc.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/smc.h`
- Purpose: socket-facing definitions for SMC and SMCD/ISM device integration.
- Important symbols: `SMC_MAX_PNETID_LEN`, `struct smc_hashinfo`, `ISM_RESERVED_VLANID`, `struct smcd_gid`, `struct smcd_dev`, `struct smc_hs_ctrl`, and `smc_call_hsbpf` macro.
- Dependencies/integration: ties SMC to device discovery (`dibs_dev`), connection arrays, per-net handshake control (`sock_net(...)->smc.hs_ctrl`), optional BPF-based SYN/SYN-ACK option control, and wait queues/workqueues.
- Risks: handshake control can be inherited and overridden dynamically; macro hides RCU dereference of per-net control state. Device object mixes connection tables, VLANs, link groups, and teardown signaling.
- Study notes: the BPF hook surface is the standout feature here. `smc_hs_ctrl` is a policy plug-in, not transport data plane logic.
