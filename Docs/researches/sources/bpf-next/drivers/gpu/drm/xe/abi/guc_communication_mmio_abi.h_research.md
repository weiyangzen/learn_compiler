# Research: sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_mmio_abi.h

Source group: `group-001830-6dbd9e45c609`
Grouped report: `Docs/researches/groups/group-001830-6dbd9e45c609_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/abi/guc_communication_mmio_abi.h`
Documents the alternate MMIO scratch-register transport used mostly during early init before CTB is established. The only concrete symbol is `GUC_MAX_MMIO_MSG_LEN`, with comments specifying up to four dwords and HXG embedding. Integration-wise it is the bootstrap path for GuC requests; risk is that maximum payload is much smaller than CTB, so action selection must respect transport constraints.
