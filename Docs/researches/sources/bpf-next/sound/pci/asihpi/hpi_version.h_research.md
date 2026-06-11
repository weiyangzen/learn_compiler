# Research: sources/bpf-next/sound/pci/asihpi/hpi_version.h

Source group: `group-004236-d38fb8495526`
Grouped report: `Docs/researches/groups/group-004236-d38fb8495526_research.md`

## `sources/bpf-next/sound/pci/asihpi/hpi_version.h`
- Purpose: single source of driver/HPI protocol version constants used for firmware compatibility checks.
- Important symbols/configuration: `HPI_VER` is `4.14.3`, `HPI_VER_STRING` is `"4.14.03"`, `HPI_LIB_VER` is `10.4.0`, and helper macros construct/extract version components.
- Dependencies/integration: `hpidspcd.c` compares firmware header version against `HPI_VER`, treating major mismatch as incompatible and minor/release mismatch as warning-only.
- Risks/study notes: changing `HPI_VER` affects firmware acceptance logic; comments indicate this is the only intended edit point for version bumps.
