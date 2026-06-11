# Research: sources/binutils-gdb/gnulib/import/m4/sys_socket_h.m4

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/m4/sys_socket_h.m4`
Handles `<sys/socket.h>` portability and ABI shape. `gl_SYS_SOCKET_H` adds OSF/1’s `_POSIX_PII_SOCKET`, checks header self-containment and `SHUT_*` macros, probes `sockaddr_storage`, `sa_family_t`, and `ss_family`, and can request generated wrapper headers via `GL_GENERATE_SYS_SOCKET_H`; helper macros also discover `winsock2.h` and `ws2tcpip.h`. This file is central for socket ABI normalization, and the key study area is how gnulib collapses Unix and Winsock capabilities into substituted `HAVE_*` state.
