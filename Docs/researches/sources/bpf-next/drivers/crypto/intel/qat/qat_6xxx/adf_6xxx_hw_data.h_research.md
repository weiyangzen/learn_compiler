# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.h

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_6xxx_hw_data.h`
Gen6 constants and inline helpers. It defines BAR indexes, fuse offsets, MSI-X/arbiter/admin CSR offsets, watchdog/ring-reset/VC control registers, RL parameters, firmware names, capability-fuse bits, and `adf_6xxx_is_wcy()`. This header is the register/ABI map for `adf_6xxx_hw_data.c` and the gen6 probe path. Risk note: WCY classification is inverted from `ICP_ACCEL_GEN6_MASK_WCP_WAT_SLICE`, so readers should verify semantics before reusing it elsewhere.
