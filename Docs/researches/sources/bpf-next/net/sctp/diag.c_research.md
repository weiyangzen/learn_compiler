# Research: sources/bpf-next/net/sctp/diag.c

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/diag.c`
Purpose: implements SOCK_DIAG/inet_diag export for SCTP endpoints and associations.

Important symbols/configuration:
- `inet_sctp_diag_fill()` is the main encoder for a netlink diag record, adding `inet_diag_msg`, memory info, SCTP info, local/peer addresses, congestion name, and optional offload stats.
- `inet_diag_msg_sctpasoc_fill()`, `..._sctpladdrs_fill()`, `..._sctpaddrs_fill()` format association basics and address arrays.
- Dump walkers:
  - `sctp_diag_dump_one()` resolves a single association lookup via transport tables.
  - `sctp_diag_dump()` streams listening endpoints first, then associations by transport traversal.
- `sctp_diag_handler` registers SCTP as `idiag_type = IPPROTO_SCTP`.

Dependencies:
- inet_diag/sock_diag core, SCTP endpoint/association/transport iterators, netlink attribute builders.

Integration role:
- Exposes SCTP socket and association state to userland diagnostics tools over `NETLINK_SOCK_DIAG`.

Risks:
- Dump logic uses callback args as traversal state; easy to misread and fragile to modify.
- Association dumps may emit endpoint info plus multiple association records depending on callback state.
- Address attributes reserve based on current counts; failure returns `-EMSGSIZE`.

Study notes:
- Separate endpoint-only (`LISTEN`) reporting from association reporting.
- Useful to correlate with `struct sctp_info` consumers in userspace.
