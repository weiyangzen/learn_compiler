## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.2.1. It defines `#define` constants for register field shifts and masks, grouped by hardware address blocks such as `gc_tcdec`, `gc_shdec`, and `gc_cppdec`. There is no executable logic here; its role is to provide stable symbolic names for packing, unpacking, and testing MMIO/register values elsewhere in the AMD DRM driver.

Important symbol patterns:

- Every register field uses paired macros:
  - `REGISTER__FIELD__SHIFT`
  - `REGISTER__FIELD_MASK`
- Masks are 32-bit constants with `L` suffix, usually matching the shifted field width.
- Full-register data fields use `0xFFFFFFFFL`, while address high fields often expose narrower masks such as `0xFFL`, `0xFFFFL`, or aligned low-address masks like `0xFFFFFFFCL`.
- The chunk starts in the middle of `GCEA_IO_WR_PRI_URGENCY_MASK` and ends in the middle of `CP_RB_VMID`, so both boundaries are partial.

Major visible register groups:

- `GCEA_*`: GCEA arbitration, priority, credit, virtual-channel reserve, latency sampling, and perf counter fields. These configure read/write priorities, burst limits, virtual channel reservations, early write-return behavior, link manager thresholds, and counter selection.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, `TCA_*`: texture/cache path controls. These include invalidation/status, L1/L2 policy registers, volatile policy bits, cache/TCC sizing and control, DSM/error-injection controls, writeback invalidate completion, soft reset, and burst arbitration.
- `SPI_SHADER_*`: graphics shader program setup for pixel, vertex, geometry, hull/local shader stages. Fields cover program base addresses, VGPR/SGPR counts, priority, float mode, scratch enable, user SGPR count, exception masks, LDS size, CU enable masks, SIMD disable masks, and user-data register payloads.
- `COMPUTE_*`: compute dispatch and shader program state. Defines dispatch dimensions/start/restart, thread counts, program address, scratch base, resource registers, VMID, static CU thread management per shader engine, temporary ring sizing, relaunch/restore fields, dispatch IDs, and compute user-data slots.
- `CP_*`, `CPC_*`, `CPG_*`, `CPF_*`: command processor and ring-buffer configuration. Includes DFY control/status/data, UTCL1 controls, interrupt info/status/enables, ring-buffer base/control/read-pointer/write-pointer polling address fields, queue priority counters, fatal error controls, and device ID.

Dependencies are purely textual C preprocessor dependencies. Consumers must include this header alongside matching register-offset headers; this file only supplies field layout, not register addresses or helper functions. It likely integrates with AMDGPU register access macros that combine masks and shifts to write hardware state.

Risks:

- These constants are hardware ABI: a wrong shift or mask can program the GPU incorrectly, corrupt command submission state, mis-handle interrupts, or break cache/TLB behavior.
- Many fields are repeated with nearly identical layouts across shader stages and cache policies; copy/paste or generated-data drift is hard to spot manually.
- Some fields use high bits such as `0x80000000L`; code using signed `long` assumptions or non-32-bit casts could behave badly.
- Partial chunk boundaries mean the visible file cannot be validated for include guards, generator metadata, surrounding address definitions, or the complete `CP_RB_VMID` definition.

Study notes:

- Treat this as register-schema data, not driver policy.
- When reading users of this file, look for macros that apply `*_MASK` and `*_SHIFT` together.
- Compare related stage registers carefully: `SPI_SHADER_PGM_RSRC1_*` and `RSRC2_*` share common fields but differ in stage-specific bits.
- For ABI/binary-tooling work, preserve exact macro names and numeric values; downstream code may depend on these names directly.
