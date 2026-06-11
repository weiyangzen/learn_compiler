# Research: sources/bpf-next/include/uapi/linux/tcp.h

Source group: `group-003881-190ab0e052d1`
Grouped report: `Docs/researches/groups/group-003881-190ab0e052d1_research.md`

## `sources/bpf-next/include/uapi/linux/tcp.h`
Purpose: major TCP userspace ABI header. Important symbols: wire `struct tcphdr` and `tcp_flag_word()` accessors, flag constants, socket options (`TCP_*`), repair structs, `tcp_info`, netlink attrs for timestamping stats, MD5/AO authentication structs, and zerocopy receive struct; depends on `<linux/types.h>`, `<asm/byteorder.h>`, and `<linux/socket.h>`. Integration role: shared vocabulary for TCP sockets, introspection, repair, authentication, and protocol-level tooling. Risks/study: header bitfields depend on endian defines, `tcp_info` is append-only and dense, and several structs use exact padding/alignment for getsockopt/setsockopt ABI.
