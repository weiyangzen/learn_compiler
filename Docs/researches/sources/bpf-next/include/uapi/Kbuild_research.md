# Research: sources/bpf-next/include/uapi/Kbuild

Source group: `group-003860-4d36496ba33d`
Grouped report: `Docs/researches/groups/group-003860-4d36496ba33d_research.md`

## `sources/bpf-next/include/uapi/Kbuild`
- Purpose: controls which `linux/` UAPI headers are not exported when architecture-specific `asm/` versions are absent.
- Important symbols/config: conditional `no-export-headers += linux/a.out.h`, `linux/kvm.h`, and `linux/kvm_para.h`, with `kvm_para.h` checking both source and generated arch include trees.
- Dependencies/integration: part of header installation/export logic for userspace kernel headers.
- Risks/study notes: these are packaging rules, not C ABI definitions; they affect what lands in exported header sets.
