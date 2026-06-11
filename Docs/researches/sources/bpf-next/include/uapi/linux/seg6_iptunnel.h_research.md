# Research: sources/bpf-next/include/uapi/linux/seg6_iptunnel.h

Source group: `group-003880-9c7aa1a67ce1`
Grouped report: `Docs/researches/groups/group-003880-9c7aa1a67ce1_research.md`

## `sources/bpf-next/include/uapi/linux/seg6_iptunnel.h`
- Purpose: route attribute definitions for SRv6 tunnel encapsulation.
- Important symbols/config: attribute enum `SEG6_IPTUNNEL_*`, `struct seg6_iptunnel_encap`, size helper `SEG6_IPTUN_ENCAP_SIZE`, and encapsulation mode enum.
- Dependencies/integration: used in route netlink attributes when attaching SRH encapsulation to routes.
- Risks: helper dereferences `srh` flexible-array pointer layout; callers must provide a fully initialized contiguous object.
- Study notes: modes distinguish inline insertion vs full encap and L2 encap variants.
