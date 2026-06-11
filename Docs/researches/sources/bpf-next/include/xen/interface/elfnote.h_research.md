# Research: sources/bpf-next/include/xen/interface/elfnote.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/xen/interface/elfnote.h`
Constants for Xen ELF notes used by loaders/hypervisors to discover kernel entry points, hypercall page location, feature requirements, PAE/PVH constraints, and dump/crash metadata. Integration is build/boot ABI rather than runtime code; risk is semantic rather than syntactic, because wrong note values can break boot or PV/PVH placement without compiler help.
