# Research: sources/bpf-next/arch/riscv/Kbuild

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/Kbuild`
Purpose: top-level RISC-V arch build directory list.

Important symbols/configuration: always builds `kernel/ mm/ net/ errata/`; conditionally adds `crypto/`, `kvm/`, `purgatory/`; exposes `boot` only as `subdir-` for cleaning.

Dependencies/integration: consumed by kbuild to recurse into RISC-V arch components.

Risks: low; main effect is inclusion/exclusion of subtrees based on config.

Study notes: this is the coarse build graph root for the RISC-V arch subtree.
