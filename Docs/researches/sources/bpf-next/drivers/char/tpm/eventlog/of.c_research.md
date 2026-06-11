# Research: sources/bpf-next/drivers/char/tpm/eventlog/of.c

Source group: `group-001088-9ef83adc247c`
Grouped report: `Docs/researches/groups/group-001088-9ef83adc247c_research.md`

## `sources/bpf-next/drivers/char/tpm/eventlog/of.c`
- Reads firmware event logs from device tree on OF platforms, including reserved-memory based logs and legacy `linux,sml-*` properties.
- Key symbols: `tpm_read_log_of()`, `tpm_read_log_memory_region()`, and handling for `"powered-while-suspended"` plus IBM `vtpm` compatibles.
- Dependencies: OF core/property APIs, reserved-memory translation, `devm_memremap()`, and `devm_kmemdup()`.
- Integration role: final fallback eventlog backend; also sets `TPM_CHIP_FLAG_ALWAYS_POWERED` from DT metadata.
- Risks/study notes: code has explicit endianness branching for physical TPM vs IBM vTPM nodes; wrong DT encoding would corrupt base/size parsing.
