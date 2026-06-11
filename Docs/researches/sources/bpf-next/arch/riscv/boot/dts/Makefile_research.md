# Research: sources/bpf-next/arch/riscv/boot/dts/Makefile

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/Makefile`
Purpose: top-level DTS subtree enumeration for RISC-V platforms.

Important symbols/configuration: `subdir-y` entries for vendor/platform families such as `allwinner`, `sifive`, `sophgo`, `starfive`, `thead`.

Dependencies/integration: kbuild recurses into each subdirectory Makefile to collect DTB targets.

Risks: none beyond omitting/misplacing platform subdirs.

Study notes: this is a manifest, not a DT source.
