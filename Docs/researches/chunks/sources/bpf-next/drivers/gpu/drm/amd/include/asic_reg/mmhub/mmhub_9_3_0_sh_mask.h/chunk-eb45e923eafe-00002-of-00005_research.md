## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_3_0_sh_mask.h`

This chunk is a generated-style AMD GPU MMHUB 9.3.0 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible portion covers `DAGB1` read/write arbitration and credit controls, then transitions into the `mmhub_ea_mmeadec` address block with `MMEA0_*` DRAM/IO grouping, priority, address normalization, and address decode fields.

Important symbol patterns:

- Every register field appears as paired macros:
  - `REG__FIELD__SHIFT`
  - `REG__FIELD_MASK`
- `DAGB1_WRCLI0` through `DAGB1_WRCLI15` share identical layouts for virtual channel, TLB credit checking, urgency thresholds, max/min bandwidth, and OSD limiting.
- `DAGB1_WR_VC0_CNTL` through `DAGB1_WR_VC7_CNTL` define per-virtual-channel storage/EA credits, bandwidth, and OSD limits.
- Pending-state registers such as `DAGB1_RDCLI_*_PENDING` and `DAGB1_WRCLI_*_PENDING` expose a full-width `BUSY` bitmask.
- Clock-gating controls appear for `DAGB1_WR_CGTT_CLK_CTRL`, `DAGB1_L1TLB_WR_CGTT_CLK_CTRL`, and `DAGB1_ATCVM_WR_CGTT_CLK_CTRL`, with delay, hysteresis, soft-stall override, and light-sleep override bits.
- Performance counter macros define low/high counter fields and config controls: `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, `CLEAR`, plus result control triggers.
- `MMEA0_DRAM_*` and `MMEA0_IO_*` sections map client IDs to groups, groups to virtual channels, lazy/flush timers, burst limits, priority aging/queueing/fixed/urgency coefficients, and urgency masks.
- `MMEA0_ADDRNORM_*` and `MMEA0_ADDRDEC*_*` define address range validation, interleave settings, base/limit/offset addresses, DRAM hole handling, hashing, chip-select enable/base/mask/config, and column/row/bank/rank selection fields.

Dependencies are purely preprocessor-level. This file likely depends on companion register address headers for the actual register offsets; this chunk only supplies field encodings. Consumers are expected to combine these macros with register read/modify/write helpers elsewhere. The `L` suffix on masks makes constants long integer literals, matching the style used by AMD register headers.

Integration role: this header is ABI/binary-tooling-relevant because these constants encode hardware register layouts. Driver code, diagnostics, firmware-adjacent tooling, or register dump decoders can use these masks and shifts to pack/unpack MMHUB control words. The visible names indicate this chunk participates in GPU memory hub request routing, arbitration, credit management, address decode, and performance observation.

Risks:

- This is a partial chunk beginning mid-definition, so the first visible `MASK 0x00001FC0L` has no complete macro name in view.
- The repeated blocks are easy to mechanically edit incorrectly; one wrong shift/mask can silently program the wrong hardware bit.
- Many fields occupy high bits, including `0x80000000L`; signedness assumptions in consumers could matter if stored in signed 32-bit types.
- Full-width masks like `0xFFFFFFFFL` should be treated as 32-bit register values despite the host C type width.
- No semantic enums are present for field values, so callers must know valid encodings from external hardware documentation or other source files.

Study notes: read this as a register schema, not hand-written logic. Focus on repeated layouts: `CLI`, `VC`, `CID`, `GROUP`, `CS`, `BANK`, `ROW`, and `COL` patterns reveal the hardware organization. When tracing usage, search for exact macro prefixes such as `DAGB1_WR_CNTL_MISC__`, `MMEA0_ADDRNORM_BASE_ADDR0__`, or `MMEA0_IO_RD_PRI_URGENCY_MASK__` in source files that perform MMIO register programming.
