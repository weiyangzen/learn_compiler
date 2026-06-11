## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_2_sh_mask.h`

This chunk is the beginning of an AMDGPU ASIC register bitfield header for MMHUB 3.0.2. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible address block is `mmhub_dagbdec`, covering DAGB0 read/write client arbitration, virtual channel, credit, bandwidth, pending-status, SDP, performance counter, and fatal-error status/control fields.

Important symbols are all `#define` macros following the AMD register convention:

- `REG__FIELD__SHIFT`: bit offset for a register field.
- `REG__FIELD_MASK`: bit mask for that field.
- Repeated client registers: `DAGB0_RDCLI0` through `DAGB0_RDCLI23`, and `DAGB0_WRCLI0` through `DAGB0_WRCLI23`, each exposing `VIRT_CHAN`, `CHECK_TLB_CREDIT`, urgency thresholds, max/min bandwidth, OSD limiter, and max OSD fields.
- Read/write DAGB controls: `DAGB0_RD_CNTL`, `DAGB0_WR_CNTL`, `*_IO_CNTL`, `*_GMI_CNTL`, `*_ADDR_DAGB`, `*_CGTT_CLK_CTRL`, and L1 TLB clock controls.
- Credit configuration: `DAGB0_RD_TLB_CREDIT`, `DAGB0_WR_TLB_CREDIT`, `DAGB0_RD_RDRET_CREDIT_CNTL`, `DAGB0_WR_DATA_CREDIT`, `DAGB0_WR_MISC_CREDIT`, FIFO credit control macros.
- Status and pending masks: many `*_PENDING__BUSY_MASK` definitions are full-width `0xFFFFFFFFL`, indicating per-client or per-bit busy tracking.
- SDP-related controls: `DAGB0_SDP_*` macros define bandwidth, priority override, VC mapping, enable, credits, tag/VC reserves, error status, request controls, arbitration, and misc behavior.
- Diagnostic/perf macros: `DAGB0_PERFCOUNTER_*`, `DAGB0_FIFO_EMPTY/FULL`, `DAGB0_*_CREDITS_FULL`.
- Fatal error reporting: `DAGB0_FATAL_ERROR_CNTL`, `CLEAR`, and `STATUS0` through visible start of `STATUS4`.

Dependencies are intentionally minimal: this header only needs the C preprocessor and include guard `_mmhub_3_0_2_SH_MASK_HEADER`. It depends conceptually on companion AMDGPU register address headers that name the registers themselves, but those are not visible in the chunk. Consumers would combine these masks/shifts with MMIO read/write helpers elsewhere in the driver.

Integration role: this file is part of generated or register-spec-derived AMDGPU hardware interface data. Driver code can use these macros to compose register values, extract field values, configure MMHUB/DAGB arbitration, tune bandwidth/credit behavior, enable or inspect performance counters, and decode fatal error status for MMHUB 3.0.2 hardware.

Risks and maintenance notes:

- The constants are hardware ABI: changing a shift or mask can silently misprogram GPU registers.
- Repetition across `RDCLI*` and `WRCLI*` makes copy/paste or generator errors hard to spot manually.
- Masks use `L` suffix and 32-bit-looking values; call sites should avoid signed-width surprises when mixing with wider integer types.
- Many fields span high bits such as `0x80000000L`; consumers should use unsigned-compatible operations where possible.
- The chunk ends mid-definition at `DAGB0_FATAL_ERROR_STATUS4__DROP_MA`, so this is an incomplete view of the file.

Study notes: treat this as a hardware register map, not business logic. The most useful way to read it is by register family: read path, write path, shared DAGB state, SDP path, performance counters, then fatal-error decode. For compiler or binary-tooling work, this file is mostly macro surface area: it affects preprocessing, symbol search, constant folding, and register-access code generation rather than runtime control flow.
