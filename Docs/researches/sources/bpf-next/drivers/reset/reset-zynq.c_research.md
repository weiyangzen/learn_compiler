# Research: sources/bpf-next/drivers/reset/reset-zynq.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-zynq.c`
- Purpose: Xilinx Zynq reset controller backed by syscon SLCR registers.
- Key symbols: bank/bit computed from ID using `BITS_PER_LONG`; assert sets the bit, deassert writes `~BIT(offset)` through `regmap_update_bits()`, status reads raw register bit.
- Dependencies/integration: syscon regmap is resolved from `syscon` phandle; resource `start` is used as register offset into the syscon address space, while resource size determines exposed reset count.
- Risks/study notes: using `~BIT(offset)` as update value relies on `regmap_update_bits()` masking behavior; driver is built-in and assumes 32/64-bit `BITS_PER_LONG` layout matches hardware banking expectations.
