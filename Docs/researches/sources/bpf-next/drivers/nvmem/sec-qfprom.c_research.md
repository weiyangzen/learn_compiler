# Research: sources/bpf-next/drivers/nvmem/sec-qfprom.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/sec-qfprom.c`
Qualcomm secure QFPROM reader that does not map registers directly; it asks secure firmware (`qcom_scm_io_readl`) to read corrected-address-space words from the physical base resource. `sec_qfprom_reg_read()` caches one 32-bit SCM read per aligned word and splats bytes out of it, while probe only records `res->start` and registers a byte-addressable NVMEM region. Study notes: integration is simple and read-only, but byte-at-a-time iteration makes large reads expensive because every 4-byte boundary triggers a firmware call.
