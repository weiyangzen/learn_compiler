# Research: sources/bpf-next/include/dt-bindings/ata/ahci.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/ata/ahci.h`
DT-binding constants for AHCI HBA/platform capabilities, split into generic HBA bits (`HBA_SSS`, `HBA_SMPS`) and port-specific capability bits (`HBA_PORT_*`). It integrates as a shared numeric vocabulary between DT and AHCI platform drivers; the main risk is mixing host-wide and per-port bitspaces.
