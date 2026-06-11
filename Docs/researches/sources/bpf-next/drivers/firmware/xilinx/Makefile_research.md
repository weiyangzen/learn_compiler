# Research: sources/bpf-next/drivers/firmware/xilinx/Makefile

Source group: `group-001300-a4f02277fedc`
Grouped report: `Docs/researches/groups/group-001300-a4f02277fedc_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/Makefile`
- Purpose: object composition for the Xilinx firmware subtree.
- Important symbols/config: core firmware build includes `zynqmp.o`, `zynqmp-ufs.o`, and `zynqmp-crypto.o` under `CONFIG_ZYNQMP_FIRMWARE`; `zynqmp-debug.o` is added only with `CONFIG_ZYNQMP_FIRMWARE_DEBUG`.
- Dependencies/integration: `zynqmp-ufs` and `zynqmp-crypto` are not independent toggles here; they ride on the main firmware config.
- Risks/study notes: this file shows feature partitioning, but the actual core `zynqmp.o` implementation is outside the provided subset.
