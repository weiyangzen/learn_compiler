# Research: sources/bpf-next/security/smack/smack_netfilter.c

Source group: `group-004203-9cd942961e08`
Grouped report: `Docs/researches/groups/group-004203-9cd942961e08_research.md`

## `sources/bpf-next/security/smack/smack_netfilter.c`

Small netfilter integration layer for Smack. It stamps outbound packets with the current socket’s outbound Smack secid using skb secmarks.

Purpose and integration role:
- Registers per-network-namespace netfilter hooks in `smack_nf_ip_init()`.
- `smack_ip_output()` runs on `NF_INET_LOCAL_OUT` for IPv4 and optionally IPv6, obtains `skb`’s full socket, reads `smk_out`, and writes `skb->secmark = skp->smk_secid`.
- Feeds the receive-side logic in `smack_lsm.c`, where `smack_from_skb()` prefers secmarks over CIPSO/NetLabel metadata.

Important symbols/configuration:
- `smack_nf_ops[]` defines outbound hooks with SELinux-first-equivalent priorities: `NF_IP_PRI_SELINUX_FIRST` / `NF_IP6_PRI_SELINUX_FIRST`.
- `smack_net_ops` uses `pernet_operations`, so hook registration is per net namespace.
- `smack_nf_ip_init()` is a no-op when `smack_enabled == 0`.

Dependencies:
- `smack_sock()` and `socket_smack` from `smack.h`.
- Netfilter hook registration APIs: `nf_register_net_hooks()`, `register_pernet_subsys()`.
- Consumers live elsewhere: receive path in `smack_socket_sock_rcv_skb()` and peer secid extraction in `smack_socket_getpeersec_dgram()`.

Risks:
- Only labels packets with an attached socket; locally generated packets without a socket bypass secmark assignment here.
- Outbound secmark correctness depends on `smk_out` being maintained correctly by socket create/relabel paths in `smack_lsm.c`.
- IPv6 support is build-gated and absent if `CONFIG_IPV6` is disabled.

Study notes:
- Read this together with `smack_from_skb()` and `smack_socket_sock_rcv_skb()` to understand secmark precedence over NetLabel/CIPSO.
- This file is narrow by design; almost all policy semantics live in `smack_lsm.c`.
