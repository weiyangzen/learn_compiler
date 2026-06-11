# Research: sources/bpf-next/samples/bpf/cookie_uid_helper_example.c

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/bpf/cookie_uid_helper_example.c`
Userspace demo that manually assembles and loads a socket-filter BPF program using `bpf_insn.h`; the program records per-socket stats keyed by socket cookie and stores UID, packet count, and byte count in a hash map. Key pieces are `maps_create`, `prog_load`, `prog_attach_iptables`, the inline BPF instruction array using helpers like `BPF_FUNC_get_socket_cookie`/`get_socket_uid`, and two test modes: live traffic printing and a UDP `SO_COOKIE` validation path. Dependencies are libbpf low-level APIs, iptables pinned-object matching, socket syscalls, and the helper macros header. Risks are privileged/environment requirements, shelling out to iptables, narrow map key sizing assumptions, and manual instruction authoring that is harder to maintain than CO-RE/libbpf skeleton style.
