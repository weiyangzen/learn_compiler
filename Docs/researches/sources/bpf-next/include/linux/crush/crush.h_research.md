# Research: sources/bpf-next/include/linux/crush/crush.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/crush/crush.h`
Defines the Ceph CRUSH data model: rule steps/masks, bucket algorithms and layouts, choose-arg overrides, map metadata, working-space structures, and destroy helpers. It is the core storage-placement ABI between map builders/decoders and the mapper; study should focus on fixed-point weights, bucket algorithm semantics, kernel vs userspace field differences, and the immutability/workspace split used by the mapping path.
