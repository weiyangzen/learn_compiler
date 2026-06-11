## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gca/gfx_7_2_sh_mask.h`

This chunk is a pure register-bitfield definition header for AMD GFX 7.2 shader/graphics hardware. It exposes `#define` pairs of `*_MASK` and `*__SHIFT` constants, intended for packing/unpacking MMIO register fields. The chunk starts mid-definition and ends at the file’s include guard terminator, so it is only a partial view of the full register map.

Important symbol families visible here:
- `TC_CFG_*`: cache policy controls for L1/L2 load/store/atomic behavior and volatile handling. These are dense bitfield tables (`POLICY_0..31`) and look central to texture/cache request policy programming.
- `TCP_WATCH*`: watchpoint address/control registers with address, VMID, mode, and valid bits.
- `TD_CGTT_*`, `TA_CGTT_*`, `CGTT_*_CLK_CTRL`: clock-gating control fields with on-delay, hysteresis, and multiple software override bits.
- `TCI_*`: texture/cache interface status and tuning knobs.
- `GDS_*`: Global Data Share control/status, protection faults, ECC/SECDED counters, atomic op registers, GWS/OA resource management, VMID partitioning, reset masks, perf counters, and debug views.
- `VGT_*`, `IA_*`, `WD_*`: the bulk of the chunk, covering draw initiation, DMA/index setup, tessellation/GS configuration, streamout, shader stage enables, busy/debug state, and perf counter selection/data.
- `DIDT_*`: dynamic power/throttling control blocks for SQ/DB/TD/TCP, with min/max power, interval sizing, and weighting tables.

Dependencies and integration role:
- This header does not contain executable logic; its dependency surface is entirely at compile time. Driver code includes it to form register values by applying these masks/shifts to raw integers.
- It is ABI/binary-tooling relevant because these constants encode the hardware contract directly. Any user of these macros is programming fixed register layouts, so correctness matters at the bit level.
- The repeated naming scheme suggests consumers can mechanically map register-field names to hardware documentation and to corresponding register address constants elsewhere in the codebase, but those address definitions are not visible in this chunk.

Risks and maintenance concerns:
- The file is macro-heavy and untyped; misuse is easy. Writing the wrong field width, forgetting to clear masked bits first, or mixing registers with similar names can silently misprogram hardware.
- Many registers expose reserved/unused bits (`RESERVED`, `UNUSED`, `SPARE`). Consumers must avoid setting them accidentally.
- Debug/perfcounter registers are especially error-prone because they encode selector, mode, and sometimes multiple packed selectors in one word.
- Since this is a generated-style constant table, a bad source generation step would propagate widely and be hard to spot in review.
- The chunk begins mid-token (`OAD_POLICY0...`), so any study based on this slice should assume missing context immediately before it.

Study notes:
- Read this as a hardware schema, not normal C logic. The key unit is the register-field pair: name, mask width, and shift position.
- The densest/high-value areas for understanding runtime behavior are `TC_CFG_*`, `GDS_*`, `VGT_*`, `IA_*`, and `WD_*`, because they control cache policy, shared-memory protection/resources, draw/tessellation/GS setup, and front-end flow.
- The large `*_DEBUG_REG*` and `*_PERFCOUNTER*` blocks indicate strong observability support in this ASIC generation; those macros are likely used for bring-up, validation, or hang diagnosis rather than normal fast paths.
- If continuing research, map these field names to the driver code that composes register values; that is where hardware intent and actual usage become clear.
