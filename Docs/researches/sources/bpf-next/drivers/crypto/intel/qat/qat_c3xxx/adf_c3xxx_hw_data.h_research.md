# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c3xxx/adf_c3xxx_hw_data.h`
c3xxx constants header. Defines BAR assignments, engine/accelerator counts and masks, softstrap CSR offset, AE-to-function map register counts, allowed clock range, and firmware filenames. It is consumed by both c3xxx probe and hw-data files. Study note: `ADF_C3XXX_SRAM_BAR` and `ADF_C3XXX_PMISC_BAR` both map to BAR 0, which matches older device layouts and is easy to misread.
