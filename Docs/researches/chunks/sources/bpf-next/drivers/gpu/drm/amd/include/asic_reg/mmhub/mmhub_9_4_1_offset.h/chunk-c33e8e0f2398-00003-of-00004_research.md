## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_offset.h`

This chunk is a generated-style AMDGPU MMHUB register offset header. It defines preprocessor constants mapping MMHUB 9.4.1 register names to MMIO register offsets, plus paired `_BASE_IDX` constants, which are consistently `1` in the visible region.

Important visible register groups:

- `mmDAGB6_*` and `mmDAGB7_*`: DAGB decoder blocks for read/write client routing, control, GMI control, virtual-channel control, credit state, pending status, FIFO state, perf counters, and reserved slots.
- `mmMMEA5_*`, `mmMMEA6_*`, `mmMMEA7_*`: memory/EA decoder blocks covering DRAM, GMI, and IO arbitration; client-to-group and group-to-VC maps; priority aging/queuing/fixed/urgency controls; address normalization; address decode hash, chip-select, mask/config/select fields; SDP arbitration and perf/EDC/DSM/error registers.
- `mmPCTL1_*`: power/control block offsets for MMHUB deep sleep, slice DAGB busy/DS allow state, UTCL2/slice replay-engine RAM access, and state-control register save ranges/exclusion sets.
- `mmVML1_1_*`, `mmVML1PL1_*`, `mmVML1PR1_*`: L1 TLB status and perf counter register offsets.
- `mmATCL2_1_*`: ATC L2 control, cache data/status, clock/power, DSM, and group real-time class registers.
- `mmVML2PF1_*`: VM L2 page-fault/protection-fault controls, fault address/default address registers, identity aperture registers, bank/parity controls, and clock control.
- `mmVML2VC1_*`: VM context controls, invalidate engine sem/request/ack registers, invalidate address ranges, and context page-table base/start address registers. The chunk ends mid-symbol after `#define mmVML2V`, so this file continues beyond the provided view.

Dependencies are implicit C preprocessor consumers in AMDGPU register access code. These macros carry no logic themselves; their integration role is to provide stable symbolic names for hardware register offsets used by driver code and related generated register-field headers.

Risks and study notes:

- This is ABI/hardware-contract-sensitive data. A wrong offset or `_BASE_IDX` can make the driver read/write the wrong MMIO register.
- The visible offsets are mostly sequential inside address blocks but include intentional gaps, such as between MMEA address decode/global control and IO ranges, and around perf/EDC registers. Do not “fix” gaps without hardware source data.
- Register families repeat across instances (`DAGB6/7`, `MMEA5/6/7`) with offset deltas. That repetition is useful for review, but edits should still treat each define as authoritative.
- The chunk is partial at both boundaries, so include guards, license text, earlier blocks, and later `VML2VC1` definitions are not visible here.
