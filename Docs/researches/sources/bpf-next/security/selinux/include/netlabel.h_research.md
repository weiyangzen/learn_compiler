# Research: sources/bpf-next/security/selinux/include/netlabel.h

Source group: `group-004200-b9ec141445a4`
Grouped report: `Docs/researches/groups/group-004200-b9ec141445a4_research.md`

## `sources/bpf-next/security/selinux/include/netlabel.h`
- Purpose: SELinux wrapper API around the NetLabel subsystem.
- Important symbols: socket/packet helpers such as `selinux_netlbl_skbuff_getsid()`, `selinux_netlbl_skbuff_setsid()`, `selinux_netlbl_socket_post_create()`, `selinux_netlbl_socket_connect()`, plus reset/free/error helpers.
- Dependencies: sockets, sk_buffs, request sockets, SCTP, AVC audit data, and `objsec.h` socket security blobs.
- Integration role: packet and socket labeling path used throughout `hooks.c` for peer SID resolution, connection labeling, and outbound labeling.
- Risks: extensive Kconfig stubbing under `CONFIG_NETLABEL` means call sites must work correctly with either real labels or `SECSID_NULL`/no-op behavior.
- Study notes: the stubs document expected fallback semantics clearly; they are worth reading before the full implementation.
