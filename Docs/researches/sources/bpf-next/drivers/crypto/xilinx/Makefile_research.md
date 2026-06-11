# Research: sources/bpf-next/drivers/crypto/xilinx/Makefile

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/xilinx/Makefile`
Build manifest for the Xilinx crypto drivers in this subset: `xilinx-trng.o`, `zynqmp-aes-gcm.o`, and `zynqmp-sha.o`, each guarded by its own Kconfig symbol. It reflects three separate hardware/firmware-backed features rather than one shared module. Study note: the AES and SHA drivers are independent objects even though both depend on the Xilinx firmware interface.
