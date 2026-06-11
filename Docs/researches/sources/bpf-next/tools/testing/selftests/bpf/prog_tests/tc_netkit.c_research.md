# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_netkit.c

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_netkit.c`
- Purpose: exercises BPF attach/query behavior on `netkit` devices for primary/peer hooks, multiple links, direct `bpf_prog_attach_opts` paths, device scoping, neighbor resolution behavior, packet type handling, and scrub/headroom/tailroom effects.
- Important symbols/config: `create_netkit()` crafts rtnetlink `RTM_NEWLINK` with `IFLA_NETKIT_*`; `send_icmp()` sends marked/prioritized ICMP via `SO_BINDTODEVICE`; constants `NETKIT_HEADROOM`, `NETKIT_TAILROOM`, `MARK`, `PRIO`, scrub flags and mode flags drive assertions.
- Dependencies: `test_tc_link.skel.h` reuses the same test program set and BSS `seen_tc*`; `netlink_helpers.h` builds custom link attrs; `tc_helpers.h` provides query/count helpers; `ip` and `ip netns` commands are used for setup.
- Integration role: extends the TCX-style attach/query model to netkit-specific attach types (`BPF_NETKIT_PRIMARY`, `BPF_NETKIT_PEER`) and device semantics such as peer namespace placement, L2/L3 mode differences, and metadata scrubbing.
- Risks: strongly kernel-feature-dependent because `netkit` and its rtnetlink attrs must exist; uses hardcoded device names and a fixed netns `"foo"`; cleanup failures could leave links/netns behind.
- Study notes: the file is valuable for understanding how new attach types reuse the same libbpf/query patterns while changing device creation, access control, and packet metadata expectations.
