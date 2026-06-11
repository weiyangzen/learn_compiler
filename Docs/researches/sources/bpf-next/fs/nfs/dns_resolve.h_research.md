# Research: sources/bpf-next/fs/nfs/dns_resolve.h

Source group: `group-003609-b6f73367f036`
Grouped report: `Docs/researches/groups/group-003609-b6f73367f036_research.md`

## `sources/bpf-next/fs/nfs/dns_resolve.h`
- Purpose: small interface header for the DNS resolver subsystem.
- Important definitions: `NFS_DNS_HOSTNAME_MAXLEN`, declaration of `nfs_dns_resolve_name()`, and conditional inline stubs for resolver init/cache lifecycle when `CONFIG_NFS_USE_KERNEL_DNS` is enabled.
- Integration role: hides the implementation split from callers. Code can always call resolver init/cache hooks without scattering `#ifdef`s elsewhere.
- Dependencies: expects `struct net` and `struct sockaddr_storage` consumers from kernel networking code.
- Risks/study notes: behavior changes materially with config; in kernel-DNS builds, init/destroy/cache hooks become no-ops, so only name resolution remains active.
