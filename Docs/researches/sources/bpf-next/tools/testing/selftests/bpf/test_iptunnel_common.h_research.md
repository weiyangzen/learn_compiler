# Research: sources/bpf-next/tools/testing/selftests/bpf/test_iptunnel_common.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/test_iptunnel_common.h`
- **Purpose:** Shared struct definitions for IP tunnel selftests.
- **Key symbols/config:** `MAX_IPTNL_ENTRIES`, `struct vip`, `struct iptnl_info` with v4/v6 unions and L2 destination MAC.
- **Dependencies/integration/risk notes:** ABI-shaped header for userspace/BPF/kernel test coordination; layout stability matters.
