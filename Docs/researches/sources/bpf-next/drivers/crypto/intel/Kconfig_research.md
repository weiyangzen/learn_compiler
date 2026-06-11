# Research: sources/bpf-next/drivers/crypto/intel/Kconfig

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/Kconfig`
Purpose: top-level Intel crypto submenu aggregator.

Important symbols/configuration:
- Includes sub-Kconfig files for `keembay`, `ixp4xx`, `qat`, and `iaa`.

Dependencies:
- Pure Kconfig composition; no code.

Integration role:
- Makes Intel crypto accelerator subdrivers selectable from the kernel config hierarchy.

Risks:
- None in code terms; behavior is entirely delegated to sourced Kconfig files.

Study notes:
- The IAA driver below is only visible to Kconfig through this include chain.
