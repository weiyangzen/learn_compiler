# Research: sources/bpf-next/include/uapi/linux/smc_diag.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/smc_diag.h`
- Purpose: socket-diagnostic netlink ABI for SMC sockets and links.
- Important symbols/config: `smc_diag_req`, `smc_diag_msg`, mode enum (`SMCR`, fallback TCP, `SMCD`), extension IDs, connection cursor/info structs, link-group info, fallback reason, and SMC-D DMB info.
- Dependencies/integration: extends inet_diag-style inspection with SMC-specific payloads; depends on `inet_diag.h` and RDMA `ib_user_verbs.h`.
- Risks: some fixed-size textual/binary fields use plain byte arrays (`gid[40]`), so callers need kernel-side formatting conventions. Extensions are optional and negotiated through `diag_ext`.
- Study notes: main model is base socket identity plus optional transport-specific nested diagnostics.
