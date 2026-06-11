# Research: sources/bpf-next/drivers/mtd/nand/raw/arasan-nand-controller.c

Source group: `group-002335-7cf115d4b8ac`
Grouped report: `Docs/researches/groups/group-002335-7cf115d4b8ac_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/arasan-nand-controller.c`
- Full raw NAND controller driver for Arasan/Xilinx hardware: uses the `nand_op_parser` framework to translate generic operations into controller register programs, handles native/GPIO chip selects, DMA-based page transfers, timing/clock selection, and optional on-host BCH ECC.
- Important symbols/config: `struct anfc_op`, `struct anand`, `struct arasan_nfc`; parser/executor path `anfc_parse_instructions()`, `anfc_exec_op()`, `anfc_op_parser`; target/timing selection in `anfc_select_target()` and `anfc_setup_interface()`; HW ECC init in `anfc_init_hw_ecc_controller()`; child-chip DT bring-up in `anfc_chip_init()`/`anfc_chips_init()`. DT compatibles are `"xlnx,zynqmp-nand-controller"` and `"arasan,nfc-v3p10"`.
- Risks/study notes: the read path explicitly distrusts hardware BCH uncorrectable reporting and re-decodes syndromes in software, which is a major behavioral detail; the controller only accepts parser patterns it knows, and it deliberately rejects generic `CMD + DATA_IN` operations except `STATUS`; GPIO-CS mode requires one spare native CS, so CS topology in DT is part of functional correctness.
