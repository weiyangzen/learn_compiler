## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD DCN 2.0 display hardware. It defines only preprocessor constants: `__SHIFT` and `__MASK` macros for programming MMIO registers in several display pipeline sub-blocks. There is no executable logic here; the file’s value is as a hardware contract map.

Visible register families:
- `HUBPREQ{0,1,2}_*`: request-generation / TTU / VM / flip / QoS / surface address programming.
- `HUBPRET{0,1,2}_*`: read-line timing, interrupt, and memory power state control.
- `CURSOR0_{0,1,2}_*`: per-pipe hardware cursor control, addresses, size/position, stereo, DM data, QoS, and power.
- `DC_PERFMON{7,8,9}_*`: performance counter selection, state, interrupt, and value registers.
- `HUBPXFC{0,1}_*`: XFC transport/buffer/delay/underflow/scaler/MPC control.
- `HUBP{1,2}_*`: surface/tile/viewport/request-size/clock/blank/underflow/perf window control.

Important symbols/configuration patterns:
- Every field is represented as a pair like `FOO__BAR__SHIFT` and `FOO__BAR_MASK`, intended for field extraction/insertion.
- The naming embeds hardware instance numbers (`0`, `1`, `2`) and sub-block identity, so consumers must select the right pipe/block-specific macro set.
- Surface programming is split across luma/chroma and primary/secondary/meta planes, e.g. `*_ADDRESS`, `*_ADDRESS_C`, `*_META_*`.
- Timing/QoS knobs are prominent: `*_TTU_*`, `*_PREFETCH_*`, `*_PER_LINE_DELIVERY*`, `*_VBLANK_PARAMETERS_*`, `*_FLIP_PARAMETERS_*`.
- Security/VM-related fields are explicit: `*_TMZ*`, `VMID`, page-table base/start/end, system aperture, protection-fault defaults, L1 TLB control.
- Power/clock gating is exposed across blocks via `*_MEM_PWR_*` and `*_CLK_CNTL`.

Dependencies and integration role:
- This header depends on a surrounding register-programming layer that reads/writes the actual registers and uses these constants to pack/unpack fields.
- It also implicitly pairs with register address definitions elsewhere; this file supplies field geometry, not register offsets.
- It is ABI/binary-tooling relevant because these constants encode exact silicon bit positions. Any caller that builds register values from these macros is directly programming the DCN hardware interface.

Risks:
- Errors here are high impact and silent: a wrong shift/mask misprograms hardware without type-system protection.
- The repeated per-instance definitions (`0/1/2`, `7/8/9`) increase copy/paste or generator drift risk; using the wrong instance macro is an easy integration bug.
- Many masks touch high bits, e.g. `0x80000000L` and `0xFFFFFFFFL`; consumers need unsigned-safe operations to avoid sign/width surprises in C expressions.
- Field families with very similar names (`PRIMARY` vs `SECONDARY`, `_C` vs non-`_C`, `_PRE` vs non-`_PRE`) are easy to confuse during debugging or bring-up.

Study notes:
- Treat this as a reference map, not behavior documentation.
- Read by block: `HUBP/HUBPREQ/HUBPRET/CURSOR/PERFMON/XFC`, then by instance number.
- For reverse tracing, start from a register write in driver code, then match the exact macro family here to see which field bits are being populated.
- Since this is a partial chunk, the visible evidence supports “generated register metadata” but not broader file structure such as guards, includes, or generation provenance.
