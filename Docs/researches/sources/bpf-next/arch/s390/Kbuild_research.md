# Research: sources/bpf-next/arch/s390/Kbuild

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/Kbuild`
- Purpose: top-level s390 arch subdirectory build list.
- Important symbols/config: always builds `kernel/`, `mm/`, `crypto/`, `net/`; conditionally includes `kvm/`, `hypfs/`, `appldata/`, `pci/`, and `purgatory/`; marks `boot` and `tools` as cleanable subdirs.
- Dependencies: directly driven by architecture Kconfig symbols.
- Integration/risk/study notes: this is the coarse-grained inclusion map; `CONFIG_ARCH_SUPPORTS_KEXEC_PURGATORY` is what pulls in s390 purgatory support.
