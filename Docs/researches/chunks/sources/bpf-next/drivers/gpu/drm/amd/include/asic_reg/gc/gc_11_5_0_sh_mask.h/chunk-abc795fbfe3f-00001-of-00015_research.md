## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield header for the GC 11.5.0 generation. This chunk is entirely preprocessor definitions: register field shift constants and bit masks, mainly for `SDMA0` register blocks. It has an include guard `_gc_11_5_0_SH_MASK_HEADER` and AMD’s permissive MIT-style license header.

Purpose: provide symbolic bit positions and masks for programming or decoding SDMA0 hardware registers. Consumers can compose register values with `*_SHIFT` and `*_MASK` macros instead of hard-coded numeric bit operations.

Important visible register groups include:

- `gc_sdma0_sdma0dec`: public SDMA0 decode/control/status space.
- Global SDMA controls: `SDMA0_CNTL`, `SDMA0_POWER_CNTL`, `SDMA0_FREEZE`, `SDMA0_WATCHDOG_CNTL`, `SDMA0_ATOMIC_CNTL`.
- Status/debug registers: `SDMA0_STATUS_REG`, `STATUS1_REG`, `STATUS2_REG`, `STATUS3_REG`, `STATUS4_REG`, `STATUS5_REG`, `STATUS6_REG`, `CLOCK_GATING_STATUS`, `FED_STATUS`.
- Addressing and tiling configuration: `SDMA0_GB_ADDR_CONFIG`, `GB_ADDR_CONFIG_READ`, `TILING_CONFIG`, `HASH`, `PHYSICAL_ADDR_LO/HI`.
- VM/UTCL1/XNACK handling: `SDMA0_UTCL1_CNTL`, `UTCL1_PAGE`, read/write status registers, invalidation registers, and read/write XNACK fault registers.
- Queue programming for `SDMA0_QUEUE0` through `SDMA0_QUEUE7`: repeated ring-buffer, indirect-buffer, doorbell, context status, scheduling, preemption, AQL, write-pointer polling, CSA address, and mid-command state/data fields.
- `gc_sdma0_sdma0hypdec`: hypervisor/virtualization-facing definitions start near the end, including `SDMA0_UCODE_ADDR/DATA`, broadcast ucode registers, VM context address, active function ID, virtual reset request, and VM control. The chunk cuts off during `SDMA0_F32_CNTL`.

Dependencies are implicit C preprocessor consumers only. The file declares no functions, types, includes, or inline helpers. It likely pairs with a corresponding register-offset header, but that is not visible here and should not be assumed beyond the naming convention.

Integration role: this is low-level ABI/binary-tooling-relevant hardware interface data. Driver code that reads, writes, dumps, or validates SDMA0 registers depends on exact mask/shift values matching the hardware specification. The repeated queue definitions encode a hardware layout pattern for eight queues, with mostly identical fields across queue instances.

Risks and gotchas:

- Values are hardware contracts; incorrect masks or shifts can silently corrupt register programming.
- Many fields use full-width or high-bit masks such as `0x80000000L`; consumers should use unsigned-width-safe operations to avoid signed promotion surprises.
- Several reserved fields are defined with masks. Writing reserved bits is generally risky unless the hardware programming sequence explicitly requires preserving or setting them.
- Address fields often start at bit `0x2` or `0x5`, reflecting alignment requirements; callers must shift or mask addresses correctly.
- This is a partial chunk; the end of `SDMA0_F32_CNTL` and any later register blocks are not visible.

Study notes: read this file as generated register metadata, not hand-written logic. Useful landmarks are the transition from global SDMA0 engine registers to queue-specific replicated blocks, then to hypervisor decode registers. For analysis, group symbols by register prefix and look for matching `__SHIFT`/`_MASK` pairs; missing field semantics must come from hardware documentation or visible driver use sites, not from this header alone.
