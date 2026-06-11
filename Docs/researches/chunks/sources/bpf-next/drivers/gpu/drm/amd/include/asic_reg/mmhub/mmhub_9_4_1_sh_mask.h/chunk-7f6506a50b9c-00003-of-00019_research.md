## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_9_4_1_sh_mask.h`

Partial chunk of an AMDGPU register bitfield header for MMHUB 9.4.1. The visible content is macro-only C preprocessor definitions mapping hardware register fields to `__SHIFT` and `_MASK` constants. It appears generated from an ASIC register description and is used by driver code to encode/decode MMIO register fields without hard-coded bit arithmetic.

Important visible register groups:

- `DAGB2_*`: tail of DAGB2 write-side definitions, including VC2-VC7 write virtual-channel controls, write credits, pending/busy status, snoop override, misc controls, FIFO/credit status, perf counters, and reserve registers.
- `DAGB3_*`: full visible block for `addressBlock: mmhub_dagb_dagbdec3`, covering read clients `RDCLI0`-`RDCLI15`, write clients `WRCLI0`-`WRCLI15`, read/write global controls, GMI controls, address/data DAGB controls, per-client max burst/lazy timer tables, VC0-VC7 credit/bandwidth controls, TLB/data/misc credits, busy-pending masks, clock-gating controls, FIFO status, perf counters, and reserves.
- `DAGB4_*`: beginning of `addressBlock: mmhub_dagb_dagbdec4`, visible through read client definitions and start of `DAGB4_RD_GMI_CNTL`.

Key field patterns:

- Client control registers use fields such as `VIRT_CHAN`, `CHECK_TLB_CREDIT`, `URG_HIGH`, `URG_LOW`, `MAX_BW_ENABLE`, `MAX_BW`, `MIN_BW_ENABLE`, `MIN_BW`, `OSD_LIMITER_ENABLE`, and `MAX_OSD`.
- VC control registers use `STOR_CREDIT`, `EA_CREDIT`, max/min bandwidth controls, OSD limiter enable, and `MAX_OSD`.
- DAGB address/data control registers expose `DAGB_ENABLE`, `ENABLE_JUMP_AHEAD`, `DISABLE_SELF_INIT`, and `WHOAMI`.
- Clock-gating controls expose `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE`, and several `LS_OVERRIDE*` bits.
- Perf counter configuration uses `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`; result control has start/stop triggers and global clear/enable bits.

Dependencies are implicit: this header depends only on the C preprocessor and consumers that know the corresponding register addresses, likely sibling offset headers. It provides masks/shifts, not register addresses or accessors. Driver code will combine these with MMIO read/write helpers and field-preparation macros.

Integration role: this file is ABI/binary-tooling relevant because these constants define the exact wire-format layout of GPU hardware registers. Any mismatch between masks/shifts and the hardware spec can corrupt low-level MMHUB scheduling, credit allocation, virtual-channel routing, clock-gating, performance counter setup, or status polling.

Risks and caveats:

- The chunk starts mid-token (`IT__SHIFT 0x0`) and ends truncated at `#defin`, so this is not a complete file view.
- Many blocks are highly repetitive across DAGB instances and read/write paths; copy-generation errors would be hard to catch by inspection.
- Full-width masks such as `0xFFFFFFFFL` for pending/busy and override fields imply callers must avoid accidentally writing all bits unless that is intended by the hardware contract.
- Reserved registers are defined with full masks, but visible code gives no semantic permission to write them.
- Constants use `L` suffixes; consumers should keep register values in suitably sized unsigned integer types to avoid signedness surprises.

Study notes: read this as a hardware layout map, not executable logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields are packed into 32-bit registers. Compare repeated DAGB2/DAGB3/DAGB4 layouts to understand per-DAGB instance duplication, then trace actual use through driver register programming code rather than trying to infer behavior from the masks alone.
