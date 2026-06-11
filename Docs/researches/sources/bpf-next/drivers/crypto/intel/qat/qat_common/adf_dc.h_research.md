# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dc.h`
Compression helper API and algorithm enum. Defines `enum adf_dc_algo` including ZSTD/LZ4/LZ4S and declares `qat_comp_build_ctx()`. Used by compression code and per-device DC builders. Study note: support in the enum does not guarantee support on each hardware generation.
