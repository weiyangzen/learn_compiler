# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.h

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen6_tl.h`
Purpose/role: declares the GEN6 telemetry DMA layout, per-slice/CMDQ/ring-pair register structs, sizing macros, and GEN6 constants used by the generic telemetry/debugfs code. Important symbols: `ADF_GEN6_CPP_NS_PER_CYCLE`, `ADF_GEN6_TL_*` size/count macros, `struct adf_gen6_tl_*_regs`, `struct adf_gen6_tl_layout`, and `ADF_GEN6_TL_MSG_CNT_OFF`.
Dependencies/integration: consumed by `adf_gen6_tl.c` and generic telemetry offset macros in `adf_tl_debugfs.h`; `adf_gen6_init_tl_data()` is compiled only under `CONFIG_DEBUG_FS`. Risks/study notes: this file is an ABI contract with firmware DMA writes, so fixed array counts and field order matter; note that max slice/CMDQ counts are per telemetry layout, not dynamically queried sizes.
