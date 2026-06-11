# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_c62x/adf_c62x_hw_data.h`
c62x constants header. Defines BAR layout, masks, softstrap offset, AE2FUNC register counts, frequency bounds, and firmware file names. Used by c62x probe/hw-data code. Study note: `ADF_C62X_MAX_AE_FREQ` is wider than the nominal `ADF_C62X_AE_FREQ`, which matters for measured-clock clamping.
