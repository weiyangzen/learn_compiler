# Research: sources/bpf-next/drivers/mtd/nand/raw/qcom_nandc.c

Source group: `group-002343-d97f6f6def63`
Grouped report: `Docs/researches/groups/group-002343-d97f6f6def63_research.md`

## `sources/bpf-next/drivers/mtd/nand/raw/qcom_nandc.c`
- Purpose: Qualcomm NAND/QPIC controller driver with heavy DMA/BAM programming, custom `exec_op` support, host ECC/raw page paths, and special handling for boot partitions whose spare bytes are not ECC-protected.
- Important symbols: `struct qcom_nand_host` holds per-chip geometry/config and ECC state; `update_rw_regs()`, `config_nand_*()` and BAM/ADM helpers prepare descriptor-driven transfers; `qcom_nand_attach_chip()` derives codeword layout/ECC mode; `qcom_nandc_codeword_fixup()` switches 516-byte vs 512-byte data layout based on `qcom,boot-partitions`.
- Dependencies/integration: depends on `nand-qpic-common.h` controller infrastructure and SoC property tables, requires clocks and DMA resource mapping, scans DT child chips, and registers partitions via `cmdlinepart`, `ofpart`, or `qcomsmem`.
- Risks/study notes: layout correctness is tightly coupled to controller-specific codeword rules and manual bad-block handling; boot-partition lookup assumes a sensible `qcom,boot-partitions` array ordering but does not sort/normalize it; several flows are stateful (`host->use_ecc`, `nandc->exec_opwrite`, dynamic BAM transaction sizing), so call ordering matters.
