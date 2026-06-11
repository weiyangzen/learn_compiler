# Research: sources/bpf-next/net/ipv4/tcp_diag.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_diag.c`
- Purpose: TCP `SOCK_DIAG`/`inet_diag` handler for dumping, querying, and optionally destroying TCP sockets over netlink.
- Important symbols/config: handler `tcp_diag_handler`; info helpers `tcp_diag_get_info()`, `tcp_diag_get_aux()`, `tcp_diag_get_aux_size()`; dump walkers `tcp_diag_dump()`, `tcp_diag_dump_one()`, and lookup `tcp_diag_find_one_icsk()`.
- Core logic: emits `inet_diag_msg` for listening, bound-inactive, established, time-wait, and request sockets. Supports auxiliary attrs for `tcp_info`, meminfo, congestion-control info, MD5SIG keys (admin-only), and active ULP metadata.
- Dependencies/integration: uses inet hash tables (`lhash2`, `bhash2`, `ehash`), `inet_sk_diag_fill()`, `sock_diag_check_cookie()`, optional `CONFIG_TCP_MD5SIG` and `CONFIG_INET_DIAG_DESTROY`, and netlink capability checks.
- Concurrency/risks: bucket walking is chunked (`SKARR_SZ=16`) to avoid long BH-disabled sections; heavy use of refcount/RCU/lock discipline. ABI layout assumptions are guarded by `BUILD_BUG_ON` for request/timewait socket field offsets.
- Study notes: this file is largely monitoring/ABI plumbing. The aux-size calculation mirrors emitted attributes and is critical for avoiding `-EMSGSIZE`.
