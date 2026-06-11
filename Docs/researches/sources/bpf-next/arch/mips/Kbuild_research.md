# Research: sources/bpf-next/arch/mips/Kbuild

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/Kbuild`
Top-level MIPS build dispatcher. It includes `arch/mips/Kbuild.platforms`, pulls in platform directories through `platform-y`, and unconditionally builds `generic/`, `kernel/`, `mm/`, `net/`, `vdso/`, plus `kvm/` under `CONFIG_KVM`.

Its purpose is subtree selection and clean traversal setup. Study note: `obj- := $(platform-y)` exists specifically so `make clean` can descend without `.config`. Risk is low; build coverage is controlled almost entirely by `platform-y`.
