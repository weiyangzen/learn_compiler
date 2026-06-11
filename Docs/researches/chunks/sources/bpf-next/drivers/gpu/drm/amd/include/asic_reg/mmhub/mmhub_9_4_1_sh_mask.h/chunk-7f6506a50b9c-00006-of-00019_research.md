## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

This chunk is a generated-style AMDGPU MMHUB 9.4.1 register bitfield header. It defines only preprocessor constants: `__SHIFT` and `_MASK` pairs for MMHUB `MMEA1_*` registers. There is no executable logic, type definition, or validation here; integration happens through other driver code that reads/writes MMIO registers using these symbolic bit positions.

Important register groups visible here:

- `MMEA1_GMI_*`, `MMEA1_IO_*`, and earlier `MMEA1_DRAM_*` priority/arbitration fields:
  - client-to-group maps: `*_CLI2GRP_MAP0/1`, mapping CID 0-31 into 2-bit groups.
  - group-to-VC maps: `*_GRP2VC_MAP`, mapping four groups to 3-bit virtual channels.
  - lazy/request accumulation controls: `*_LAZY`.
  - CAM depth/reorder controls: `*_CAM_CNTL`.
  - priority models: `*_PRI_AGE`, `*_PRI_QUEUING`, `*_PRI_FIXED`, `*_PRI_URGENCY`, `*_PRI_QUANT_PRI1/2/3`.
  - urgency masks: one bit per CID via `*_PRI_URGENCY_MASKING`.

- Address normalization and decode configuration:
  - `MMEA1_ADDRNORM_BASE_ADDR0..5`, `LIMIT_ADDR0..5`, and selected `OFFSET_ADDR1/3/5`.
  - DRAM/GMI hole controls and NP2 channel config.
  - `MMEA1_ADDRDEC_BANK_CFG`, `ADDRDEC_MISC_CFG`.
  - DRAM/GMI address hash controls for banks, pseudo-channel, chip-select, and harvesting.
  - `MMEA1_ADDRDEC0/1/2_*` repeated structures for base address, address masks, address config, bank/row/column/rank-multiply selectors, primary and secondary chip-selects.

- SDP arbitration and credits:
  - `MMEA1_SDP_ARB_DRAM`, `MMEA1_SDP_ARB_GMI`, `MMEA1_SDP_ARB_FINAL`.
  - per-domain priorities: `MMEA1_SDP_DRAM_PRIORITY`, `GMI_PRIORITY`, `IO_PRIORITY`.
  - tag and VC credit reservation: `MMEA1_SDP_CREDITS`, `TAG_RESERVE0/1`, `VCC_RESERVE0/1`, `VCD_RESERVE0/1`.
  - request behavior: `MMEA1_SDP_REQ_CNTL`.

- Miscellaneous observability/control:
  - `MMEA1_MISC` toggles relative priority, early write return per VC, link manager behavior, and chip-select switching preferences.
  - `MMEA1_LATENCY_SAMPLING` selects sampler domains, request types, atomic modes, and VC masks.
  - `MMEA1_PERFCOUNTER_LO/HI` and `MMEA1_PERFCOUNTER0_CFG/1_CFG` define performance counter value/config fields; the chunk cuts off during `PERFCOUNTER1_CFG`.

Dependencies are implicit C preprocessor use only. The constants are ABI/binary-tooling relevant because they encode hardware register layout: any consumer that composes MMIO values depends on these exact masks and shifts matching the ASIC specification.

Risks are mostly register-definition risks: a wrong mask or shift silently writes the wrong hardware bits; repeated generated patterns make manual review hard; high-bit masks such as `0x80000000L` require care with signedness and integer width in downstream expressions. The chunk begins and ends mid-file, so include guards, surrounding register address definitions, and consumers are not visible.

Study notes: the file follows a consistent naming convention, `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Many groups are structurally repeated across DRAM/GMI/IO and read/write paths, so comparing homologous blocks is useful for spotting anomalies. Address decode sections are denser and more hardware-topology specific; prioritize understanding `BASE/LIMIT/OFFSET`, hash, chip-select, and selector fields before modifying any memory-routing logic.
