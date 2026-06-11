# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.h`
4xxx hardware constants header. Defines engine counts/masks, parity/RAS masks, firmware filenames for 4xxx and 402xx SKUs, rate-limiting constants, and nominal AE frequency. Consumers are `adf_4xxx_hw_data.c` and module metadata in the driver. Study note: this file is the authoritative source for firmware blob names exposed via `MODULE_FIRMWARE()`.
