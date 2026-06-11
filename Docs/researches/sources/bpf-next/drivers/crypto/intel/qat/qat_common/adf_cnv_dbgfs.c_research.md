# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_cnv_dbgfs.c`
Debugfs exporter for compression/translation (CNV) error stats. It queries per-AE stats through admin commands, decodes packed error type/info fields, builds a temporary `cnv_err_stats` array at file open, and prints a table via seq_file. Dependencies are debugfs, admin CNV stat queries, compression capability detection, and error bit definitions. Integration role is observability for compression-capable devices only. Risks: data is snapshot-at-open, not live; non-compression AEs are skipped; error-info sign extension rules depend on error type.
