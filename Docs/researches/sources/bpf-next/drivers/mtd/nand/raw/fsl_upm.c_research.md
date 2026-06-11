# Research: sources/bpf-next/drivers/mtd/nand/raw/fsl_upm.c

Source group: `group-002338-db2192affa78`
Grouped report: `Docs/researches/groups/group-002338-db2192affa78_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/fsl_upm.c`
- Purpose: minimal NAND controller driver for Freescale UPM-backed memory interfaces, using generic `exec_op` rather than legacy callbacks.
- Important symbols/config: `struct fsl_upm_nand` bundles `nand_controller`, chip, UPM descriptor, MMIO base, per-chip ready/busy GPIOs, and address-line chip-select offsets.
- Core logic: `func_exec_instr()` maps NAND op instructions onto UPM command/address patterns plus direct byte I/O; ready/busy waits use GPIO if present, else software polling; `fun_exec_op()` selects the target chip via `op->cs`.
- Integration role: DT-driven probe discovers UPM offsets and optional multi-chip address-line mapping, initializes software Hamming ECC defaults, runs `nand_scan()`, and registers one MTD device.
- Dependencies: `asm/fsl_lbc.h` UPM helpers (`fsl_upm_find`, `fsl_upm_run_pattern`), OF properties for offsets/chip mapping, GPIO descriptors.
- Risks/study notes: only bytewise data transfer is implemented; no controller-side ECC acceleration; only the first child flash node is bound; multi-chip support depends entirely on address-offset property correctness.
