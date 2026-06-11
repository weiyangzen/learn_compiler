# Research: sources/bpf-next/net/sunrpc/Kconfig

Source group: `group-004142-eb7ab1801142`
Grouped report: `Docs/researches/groups/group-004142-eb7ab1801142_research.md`

## `sources/bpf-next/net/sunrpc/Kconfig`
- Purpose: Kconfig surface for SUNRPC, GSS, debugging, tests, and RDMA transport.
- Important symbols/configuration: base symbols `SUNRPC`, `SUNRPC_GSS`, `SUNRPC_BACKCHANNEL`, `SUNRPC_SWAP`, Kerberos support `RPCSEC_GSS_KRB5` plus enctype suboptions, `RPCSEC_GSS_KRB5_KUNIT_TEST`, debug knobs `SUNRPC_DEBUG` / `SUNRPC_DEBUG_TRACE`, and RDMA transport `SUNRPC_XPRT_RDMA`. Several entries `select` crypto or support symbols automatically.
- Integration/risk/study notes: defaults are intentionally opinionated in a few places (`RPCSEC_GSS_KRB5` default y, AES/SHA1 enctype default y, RDMA defaulting with InfiniBand). Debugging depends on `SYSCTL` or `TRACING`, so instrumentation availability is build-dependent.
