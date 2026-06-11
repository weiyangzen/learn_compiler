# Research: sources/bpf-next/include/linux/openvswitch.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/openvswitch.h`
- Small kernel-private extension atop the UAPI Open vSwitch header.
- Important symbols/config: includes `uapi/linux/openvswitch.h` and adds `OVS_CLONE_ATTR_EXEC`.
- Dependencies/integration: extends the netlink action attribute namespace for kernel-side OVS clone behavior.
- Risks/study notes: this is protocol/ABI-sensitive; the comment defines semantics for flow-key preservation during clone execution.
