# Research: sources/bpf-next/net/sctp/Makefile

Source group: `group-004135-077bdf147ee9`
Grouped report: `Docs/researches/groups/group-004135-077bdf147ee9_research.md`

## `sources/bpf-next/net/sctp/Makefile`
Purpose: declares how SCTP core and diag objects are built.

Important symbols/configuration:
- `obj-$(CONFIG_IP_SCTP) += sctp.o`
- `sctp-y` lists the core SCTP object files, including state machine, protocol, socket, auth, offload, stream schedulers, and interleaving support.
- `obj-$(CONFIG_INET_SCTP_DIAG) += sctp_diag.o`, with `sctp_diag-y := diag.o`.
- Optional pieces:
  - `sctp-$(CONFIG_SCTP_DBG_OBJCNT) += objcnt.o`
  - `sctp-$(CONFIG_PROC_FS) += proc.o`
  - `sctp-$(CONFIG_SYSCTL) += sysctl.o`
  - `sctp-$(subst m,y,$(CONFIG_IPV6)) += ipv6.o`

Dependencies:
- Kbuild symbol expansion and conditional compilation.

Integration role:
- Shows module boundaries: most SCTP code links into `sctp.o`; diagnostics are separate.

Risks:
- IPv6 object inclusion uses `$(subst m,y,...)`, so module/built-in handling is normalized.
- Feature reachability depends on Kconfig; static analysis must track these guards.

Study notes:
- Useful as an index for the subsystem’s internal layering and optional compilation units.
