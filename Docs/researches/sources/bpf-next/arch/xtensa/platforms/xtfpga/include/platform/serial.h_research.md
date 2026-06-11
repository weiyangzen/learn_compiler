# Research: sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/serial.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xtfpga/include/platform/serial.h`
- Purpose: board-specific serial clock definition.
- Important symbols/config: `BASE_BAUD` is read dynamically from `XTFPGA_CLKFRQ_VADDR / 16`.
- Dependencies: includes `platform/hardware.h`; expects clock register MMIO to be readable at runtime.
- Integration role: supports serial setup on variable-frequency FPGA bitstreams.
- Risk/study note: this macro dereferences MMIO directly, so repeated use implies repeated reads.
