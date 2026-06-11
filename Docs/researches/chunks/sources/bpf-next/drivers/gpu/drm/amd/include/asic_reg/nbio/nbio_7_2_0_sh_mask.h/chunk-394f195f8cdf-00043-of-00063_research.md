## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a partial view of a generated AMDGPU NBIO 7.2.0 register shift/mask header. It defines preprocessor constants for individual hardware register fields, using the common pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible content is data-only C preprocessor configuration, not executable logic.

Purpose and integration role: these macros let AMDGPU driver code compose, extract, or test bitfields in NBIO-related MMIO/config registers without hard-coded literals. They are ABI/binary-tooling relevant because the numeric masks and shifts encode hardware register layout; incorrect values would cause wrong MMIO programming or status decoding.

Important visible register groups:

- `NP_DMA_DROPPED_LOG_LOWER/UPPER`: per-bit masks/shifts for dropped DMA log words.
- `PCIE_VDM_*`: PCIe vendor-defined message controls, bus range fields, MCTP/APMTP master IDs, and node presence.
- `STALL_CONTROL_XBARPORT[0-6]_[0-1]`: repeated request/response stall-enable fields for virtual channels VC0-VC5 and VC7 across XBAR ports.
- `FASTREG*` and `FASTREGCNTL*`: MMIO enable/lock bits plus base address fields split into low/high registers.
- `SCRATCH_4/5`: full 32-bit scratch registers.
- `TRAP_*`: trap status, request, request data/byte strobe, response control/data, and sixteen trap comparator blocks `TRAP0` through `TRAP15`.
- `SB_*`: PCI/bridge-style fields for command bits, secondary/subordinate bus numbers, IO/memory/prefetchable windows, VGA/ISA bridge controls, power state, slot power, CRS visibility, and ARI forwarding.
- `MCA_SMN_INT_*`: MCA/SMN interrupt address, aperture ID, and cross-trigger fields.
- `PARITY_*` and `RAS_GLOBAL_STATUS_*`: RAS parity thresholds, injection controls, severity controls, global status bits, per-group uncorrected/corrected/UCP error status, and corrected parity counters.

Dependencies are implicit: consumers need the matching register address header and AMDGPU helper macros/functions that perform MMIO reads/writes and field packing. This file itself has no includes, types, functions, or runtime dependencies visible in the chunk.

Risks:

- The chunk begins and ends mid-definition, so this is not a complete file view.
- Constants use `L`-suffixed integer literals; consumers should avoid signedness surprises around `0x80000000L` on platforms where `long` width/sign matters.
- Many repeated groups are mechanically generated; copy/generated-data errors would be hard to spot manually.
- Trap and RAS/parity fields look operationally sensitive: using the wrong mask/shift could alter error injection, interrupt routing, trap matching, or status interpretation.

Study notes:

- Treat this as authoritative hardware layout data, not hand-written logic.
- Repeated group families reveal structure: XBAR ports share identical VC field spacing, trap comparators share the same enable/address/command/mask layout, and parity status groups expose one bit per detected ID.
- Address fields often start at bit 2 or higher, implying alignment constraints for programmed addresses.
- Full-register data/status fields use `0xFFFFFFFFL`, while narrow controls use small masks with explicit shifts.
