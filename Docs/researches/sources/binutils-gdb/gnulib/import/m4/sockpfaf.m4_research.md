# Research: sources/binutils-gdb/gnulib/import/m4/sockpfaf.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sockpfaf.m4`
Purpose: compile-test presence of IPv4, IPv6, and Unix-domain socket families and related structs. Important symbols: `gl_SOCKET_FAMILIES`, `gl_SOCKET_FAMILY_UNIX`, `HAVE_IPV4`, `HAVE_IPV6`, `HAVE_UNIXSOCKET`. Dependencies: `gl_SYS_SOCKET_H`, headers `<netinet/in.h>`, `<ws2tcpip.h>`, `<sys/un.h>`. Integration role: provides coarse capability flags for network code. Risks: compile-time existence of types/macros may overstate runtime support. Study notes: family support is inferred from address-family constants and struct availability, not from actual socket calls.
