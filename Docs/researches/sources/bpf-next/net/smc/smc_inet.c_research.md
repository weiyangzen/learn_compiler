# Research: sources/bpf-next/net/smc/smc_inet.c

Source group: `group-004141-c6b5e113566b`
Grouped report: `Docs/researches/groups/group-004141-c6b5e113566b_research.md`

## `sources/bpf-next/net/smc/smc_inet.c`
Purpose: registers the AF_INET/AF_INET6 socket protocol plumbing for `IPPROTO_SMC`.

Important symbols/config:
- `smc_inet_prot` and optional `smc_inet6_prot` define the `struct proto` instances with SMC hash tables and `sizeof(struct smc_sock)`/`sizeof(struct smc6_sock)`.
- `smc_inet_stream_ops` and `smc_inet6_stream_ops` wire standard socket ops to SMC implementations like `smc_connect`, `smc_sendmsg`, `smc_recvmsg`.
- `smc_inet_init_sock` initializes common SMC socket state and creates the companion CLC socket.

Dependencies/integration:
- Bridges the generic networking stack to SMC transport code in `smc.h`.
- Initialization order matters: protocol registration, then protosw registration, with mirrored cleanup on failure.

Risks:
- `smc_inet_init_sock` depends on `smc_create_clcsk`; failure leaves socket creation aborted at the protocol layer.
- IPv6 path has a custom wrapper struct to provide `ipv6_pinfo_offset`; size/layout changes would be delicate.

Study notes:
- This file is thin but defines how SMC becomes a first-class stream protocol in the kernel.
