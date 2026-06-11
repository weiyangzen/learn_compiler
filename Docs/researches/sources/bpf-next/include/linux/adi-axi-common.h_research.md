# Research: sources/bpf-next/include/linux/adi-axi-common.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/adi-axi-common.h`
- Purpose: common register/version/FPGA-info definitions for Analog Devices AXI IP cores.
- Important symbols/configuration: version register offsets, semantic-version packing/unpacking macros, inline `adi_axi_pcore_ver_gteq()`, FPGA info field extractors, and enums for FPGA technology/family/speed grade.
- Dependencies/integration: very low-level; only needs kernel integer types.
- Risks: `adi_axi_pcore_ver_gteq()` compares only major/minor, ignoring patch level by design.
- Study notes: this header is a reusable hardware-description vocabulary for multiple ADI FPGA drivers.
