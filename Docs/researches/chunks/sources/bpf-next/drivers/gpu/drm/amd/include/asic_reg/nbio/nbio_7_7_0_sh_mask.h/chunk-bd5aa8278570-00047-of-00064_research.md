## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.7.0. It contains only C preprocessor `#define`s for register field shifts and masks, grouped by register comments and `addressBlock` comments. The visible portion covers BIF1 PCIe link/control/status, reset, clock/power gating, performance counters, strap capabilities, trap/CAM/debug plumbing, SMU/FASTREG apertures, and NB miscellaneous configuration.

Important symbol pattern: each field is exposed as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. Consumers can compose register values by shifting field values by `__SHIFT` and masking with `_MASK`; this file itself has no functions, structs, includes, or runtime logic in the visible chunk. Masks use 32-bit hex constants with `L` suffix, frequently full-width `0xFFFFFFFFL`.

Major visible register groups:

- `BIF1_PCIE_LC_*`: PCIe link controller state/status, previous state history, link width, lane inactivity, power management CLKREQB mapping, and debug lane selection.
- `BIF1_PCIE_P_*`, `RX_*`, `TX_*`: PHY/protocol controls and status, last TLP capture, RX/TX attribute overrides, TX tracking, credit and idle status.
- `BIF1_PCIE_STRAP_*`: PCIe feature strap capability fields for function 0, NTB, misc PCIe generations/features, I2C debug, and PI/test controls.
- `BIF1_PCIE_PERF_*`: global performance counter control and repeated TXCLK counter banks, with event selectors and full bits.
- `BIF1_SWRST_*`: software reset command/status/control registers, reset-enable/write-enable/atomic-enable fields, endpoint reset controls, and per-PCS reset fields.
- `BIF1_CPM_*`, `BIF1_LC_CPM_*`: clock/power management, dynamic clock gating, L1/L1.1/L1.2 power gating, idle state indicators, and per-port gate controls.
- `BIF1_PCIE_PRBS_*`: PRBS test configuration, status, bit counters, and per-lane error counters.
- `NB_*`, `SMU_*`, `FASTREG_*`: northbridge MMIO apertures, bus numbering, top-of-DRAM windows, SMU/FASTREG base address registers, scratch registers, revision ID, and CPU/SMU blocking status.
- `TRAP_*`, `CAM_*`: trap request/response metadata, data payload registers, trap match configuration, CAM target address/data/mask registers.
- `STALL_CONTROL_XBARPORT*`: repeated request/response stall control fields per crossbar port and virtual channel.

Dependencies are purely compile-time: downstream AMDGPU/NBIO code needs the matching address-definition header to know register offsets, while this header supplies only bit layout. There are no visible dependencies on Linux APIs, generated helper macros, or types in this chunk.

Integration role: this file is ABI/binary-tooling-relevant because it defines the exact MMIO register bit encodings used by kernel code when programming AMD NBIO/PCIe hardware. Any mismatch between masks/shifts and hardware documentation can cause incorrect reset sequencing, PCIe capability exposure, power gating behavior, interrupt routing, memory aperture setup, or debug/trap behavior.

Risks and gotchas:

- This is a partial file view: the first line is mid-definition and the chunk ends at `TRAP4_COMMAND__Trap4Cmd1__SHIFT`, so file guards, includes, earlier fields, and later fields are not visible.
- Many fields are hardware control bits for reset, power gating, strap/capability exposure, and MMIO aperture locking; accidental use in write paths can have device-wide effects.
- Several names contain repeated `MASK_MASK` or `CNTL_MASK` patterns, e.g. `PCIE_CLKREQB_0_CNTL_MASK_MASK`; these look generated and should not be “cleaned up” without checking all consumers.
- Repeated register families are easy to index incorrectly by hand, especially `PERF_CNTL_TXCLK*`, `PRBS_ERRCNT_*`, `SWRST_CONTROL_*`, `TRAP*`, and `STALL_CONTROL_XBARPORT*`.
- Address-sized fields often split low/high registers and use alignment shifts, such as `*_ADDR_LO__SHIFT 0x2` or base fields shifted by `0xc`/`0x14`; callers must preserve alignment semantics.

Study notes: read this together with the corresponding NBIO 7.7.0 register offset header and the AMDGPU NBIO/PCIe implementation that consumes these macros. Treat the comments as register group boundaries, not documentation of behavior. The useful review strategy is to trace specific masks from this header into register read-modify-write sites and verify whether callers correctly clear the mask before inserting shifted values.
