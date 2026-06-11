# Research: sources/bpf-next/drivers/mtd/nand/ecc-sw-hamming.c

Source group: `group-002334-8e40d211732b`
Grouped report: `Docs/researches/groups/group-002334-8e40d211732b_research.md`

## `sources/bpf-next/drivers/mtd/nand/ecc-sw-hamming.c`
- Purpose: software 1-bit Hamming ECC engine for 256- or 512-byte steps.
- Important symbols/config: core logic lives in `ecc_sw_hamming_calculate()` and `ecc_sw_hamming_correct()`, using large precomputed parity/address lookup tables and optional SmartMedia byte ordering (`sm_order`). `nand_ecc_sw_hamming_init_ctx()` selects default OOB layouts for 8/16/64/128-byte OOB devices and sets `strength = 1`.
- Dependencies/integration: another generic ECC engine implementation consumed through `ecc.c`; uses request tweaking and MTD OOB layouts.
- Risks: if no custom OOB layout exists, only a small set of OOB sizes is supported. The low-level calculator assumes aligned buffers for best performance; unaligned access is not forbidden but is explicitly noted as a penalty.
- Study notes: unlike BCH, this engine is fixed-function and compact. The correction path distinguishes data-bit errors, ECC-bit errors, and uncorrectable syndromes entirely from the three ECC bytes.
