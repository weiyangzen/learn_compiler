# Chunk Research: chunk_1fd18afd670a_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`  
Line range: 1-2367

## Scope

This chunk is the opening portion of a generated AMD GPU MMHUB 1.8.0 register shift/mask header. It contains the license, include guard, and the first 2,177 preprocessor definitions for bit positions and bit masks. The covered register space starts at `aid_mmhub_dagb_dagbdec0`, fully describes the visible `DAGB0` read/write DAGB decoder fields, begins `aid_mmhub_dagb_dagbdec1`, and ends mid-definition in `DAGB1_RD_VC4_CNTL`.

The file is declarative hardware metadata, not executable code. It supplies `REG_SET_FIELD`, `REG_GET_FIELD`, direct mask tests, and direct bitwise updates with the constants needed to encode and decode 32-bit MMHUB registers.

## APIs And Entry Points

- Include guard API: `_mmhub_1_8_0_SH_MASK_HEADER` protects this header from duplicate inclusion.
- Public macro naming convention: each hardware register field is exposed as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Primary consumer pattern: `REG_FIELD_SHIFT(reg, field)` and `REG_FIELD_MASK(reg, field)` in `amdgpu.h` paste the register and field tokens into these macro names. `REG_SET_FIELD(orig, reg, field, value)` clears `reg__field_MASK` in `orig` and ORs the shifted field value; `REG_GET_FIELD(value, reg, field)` masks and shifts back down.
- Paired register-address dependency: this header intentionally does not define register addresses. The matching `mmhub_1_8_0_offset.h` provides `regDAGB*` offsets and `_BASE_IDX` values for the same register names.
- Direct in-tree include visible for this exact header: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes both `mmhub_1_8_0_offset.h` and this mask header.

## Register Groups Covered

- Lines 27-746 define `DAGB0` read-side fields for `RDCLI0` through `RDCLI15`, read control, GMI control, address DAGB, output burst and lazy timer controls, clock-gating controls, address-client burst/timer tables, virtual-channel controls, read misc credit pools, TLB and read-return credits, read-client pending status registers, and no-alloc override registers.
- Lines 747-1590 define `DAGB0` write-side counterparts for `WRCLI0` through `WRCLI15`, write control, GMI control, address and data DAGB controls, address/data client burst and lazy timer tables, write virtual-channel controls, write misc credits, OSD and atomic FIFO credits, GPU snoop override registers, write-client pending status registers, DBUS pending status registers, and no-alloc override registers.
- Lines 1591-1771 define common `DAGB0` control/status/diagnostic fields: delay programming, global misc control, crossbar/interrupt/FC/UAT/HD activity selectors, fatal error control/clear/status registers, FIFO and credit fullness status, performance counter low/high result registers, performance counter selector/configuration registers, result control, and L1 TLB register read/write helper fields.
- Lines 1786-2367 begin `aid_mmhub_dagb_dagbdec1` with the `DAGB1` read-side structure. This chunk covers `RDCLI0` through `RDCLI15`, read control, GMI control, address DAGB, output burst/lazy timer controls, read clock-gating controls, address-client burst/timer tables, `RD_VC0_CNTL` through `RD_VC3_CNTL`, and the first four shift macros for `RD_VC4_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. Its "flow" is structural:

1. The C preprocessor accepts or skips the body based on `_mmhub_1_8_0_SH_MASK_HEADER`.
2. Consumers include this header after or alongside the MMHUB offset header.
3. Driver code names a register and field through `REG_SET_FIELD`, `REG_GET_FIELD`, direct `*_MASK` bit operations, or direct shifts.
4. The preprocessor expands token-pasted field names to this header's constants.
5. MMIO read/write helpers such as `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` move the encoded values to or from hardware registers defined by the paired offset header.

The visible `mmhub_v1_8.c` consumer uses the paired DAGB register offsets for `mmhub_v1_8_init_snoop_override_regs()`: it computes the spacing from `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE`, iterates DAGB instances, and sets SDMA bit 15 in `WRCLI_GPU_SNOOP_OVERRIDE` and `_VALUE`. The masks in this chunk define those registers as 32-bit `ENABLE` fields, although that function uses a literal bit for the SDMA client.

## State And Data Flow

- The constants describe packed 32-bit hardware state. Each register field has a shift count and a mask; consumers are responsible for keeping field values within the mask width before shifting.
- `RDCLI*` and `WRCLI*` client entries share a repeated layout: virtual channel, TLB-credit checking, high/low urgency thresholds, max/min bandwidth enable and value fields, OSD limiter enable, and max OSD fields.
- Read and write DAGB control registers hold arbitration and scheduling state such as SCLK frequency encoding, bandwidth windows, IO level override/compliance, shared VC count, jump-ahead behavior, DAGB enable bits, self-init disable, `WHOAMI`, and jump mode.
- Burst and lazy timer registers pack 4-bit entries for virtual channels or client groups into one 32-bit value. The `_MAX_BURST0`/`_LAZY_TIMER0` groups cover clients 0-7, while the `1` variants cover clients 8-15.
- VC control registers pack storage/EA credits, bandwidth limiter enables and values, OSD limiter enable, and max OSD fields.
- Pending/full/status registers generally expose wide or full-width busy/full bitmaps. Examples include `*_PENDING__BUSY_MASK` values of `0xFFFFFFFFL`, FIFO full/empty status, and credit-full registers.
- Fatal error status fields distinguish conditions such as poisoned TLP, poisoned completion, illegal CDB/HCDB/NCB packets, OSD errors, bad TLP/EA returns, and route/flow-specific error fields. Control and clear registers expose full-width `ENABLE` or `CLEAR` fields.
- Performance counter config fields select events, read/write path, clients, virtual channels, source, and engine, while result registers expose low/high counter values.

## Dependencies

- `mmhub_1_8_0_offset.h` is required for register addresses matching these field names.
- `amdgpu.h` supplies `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD`, which rely on this exact macro naming convention.
- SOC15 register helpers from the AMDGPU driver stack perform the actual MMIO access. This chunk only provides bit encoding constants.
- Hardware register layout is an external dependency. The header appears generated from AMD ASIC register descriptions; manual changes risk diverging from the hardware spec and from adjacent generated headers.
- Similar MMHUB generation families exist in the same directory (`mmhub_1_7`, `mmhub_2_*`, `mmhub_3_*`, `mmhub_4_*`, `mmhub_9_*`), and several share matching DAGB field layouts. Cross-version similarity can help infer repeated patterns but should not be treated as proof for this ASIC without the exact header.

## Risks And Edge Cases

- The line range ends inside `DAGB1_RD_VC4_CNTL`. Only `STOR_CREDIT`, `EA_CREDIT`, `MAX_BW_ENABLE`, and `MAX_BW` shift macros are visible here; the remaining shifts and all masks for this register are in the next chunk.
- Field values are not range-checked by these macros. `REG_SET_FIELD` masks after shifting, so oversized field values are truncated silently.
- Many registers are repeated client tables with nearly identical layouts. Copy/paste or generation drift in one client definition could be hard to notice during review because most blocks look intentionally repetitive.
- Direct bit manipulation, as seen in the snoop override consumer, can bypass the named field semantics. It is correct only if the literal bit position matches the hardware client map.
- Full-width masks use `0xFFFFFFFFL`. On normal kernel targets this is usable as a 32-bit register mask, but signedness and integer promotion should be considered in any new arithmetic using these constants.
- The header only names bit positions and masks, not access permissions, reset values, volatile behavior, side effects, or required programming order. Those constraints must come from hardware documentation or from driver sequencing code.
- Clock-gating and low-power override fields (`*_CGTT_CLK_CTRL`) can affect hardware availability; incorrect writes could alter gating behavior, but this chunk does not contain the policy code that writes them.
- Fatal error control/clear/status fields are sensitive diagnostics. Confusing clear bits with status bits, or writing full-width values without a mask-aware sequence, could lose error state.

## Unresolved Cross-Chunk References

- `DAGB1_RD_VC4_CNTL` continues immediately after line 2367 with additional shift macros and masks.
- The rest of `DAGB1` read-side groups, all `DAGB1` write-side groups, later DAGB instances, and additional MMHUB blocks are outside this chunk.
- The final `#endif` for `_mmhub_1_8_0_SH_MASK_HEADER` is outside this line range.
- Runtime behavior depends on consumer code in `mmhub_v1_8.c` and shared AMDGPU register helpers, most of which operate on fields outside this specific chunk.
- Address definitions, reset defaults, and any generated enum meanings are outside this file or outside this chunk; this range should be merged with offset/default/enum research before drawing per-file conclusions.
