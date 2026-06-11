## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`

This chunk is the tail of an AMD GPU GC 10.1.0 register-offset header. It defines preprocessor constants mapping symbolic register names to MMIO or indirect-register offsets, plus matching `_BASE_IDX` constants for many `mm*` registers. It is data/configuration source rather than executable logic.

Important symbol groups visible here:

- `mmCGTS_*` and `mmCGTT_*`: clock-gating / clock-control registers for shader arrays, WGPs, CUs, SIMD blocks, SPI, SQ, SX, TD/TA/TCP, DB/CB, GL2, CP, RLC, and related GC blocks.
- `mmCP_*`: command processor microcode and instruction-cache base/control registers, including PFP, ME, CE, CPC, MEC, and MES aliases.
- `mmRLC_*`: RLC virtualization, timers, interrupt, checksum, microcode, scratch, IRAM, SRM, semaphore, and bootload register offsets.
- `mmSDMA0_*` / `mmSDMA1_*`: SDMA hypervisor-side microcode, VM context, VF enable, reset, context register type, and VM control offsets.
- `mmGCMC_*` / `mmGCVM_*`: graphics VM shared hypervisor registers, including VF framebuffer size/offset entries for VF0-VF31, MARC base/reloc/length registers, IOMMU controls, and per-VF PCIe ATS controls.
- `ixGC_CAC_*`, `ixSE_CAC_*`: indirect CAC/power accounting, stall-pattern, accumulator, override, LUT, and fixed-pattern counter registers.
- `ixGLB_*`, `ixSE_*`: SPM sample-delay indirect registers for global and shader-engine blocks.
- `ixSQ_*`: SQ wave debug/status register offsets, including wave mode/status, PC, instruction, TTMP registers, `EXEC`, scratch, XNACK mask, and interrupt-word aliases.
- `ixDIDT_*`: DIDT throttle/stall/power-control registers for SQ, DB, TD, and TCP, with repeated control, EDC, weight, pattern, and event-counter layouts.

Dependencies are implicit C preprocessor usage only: downstream AMDGPU source can include this header and use the constants with register access macros. The visible chunk itself has no includes, types, functions, or runtime dependencies.

Integration role: this file is part of the ASIC register ABI surface inside the AMD DRM driver. The numeric offsets must match hardware documentation/generated register databases. Many names are structured for generated access patterns: `mm*` MMIO-style symbols often have a corresponding `_BASE_IDX`, while `ix*` symbols represent indirect-indexed register spaces.

Risks and maintenance notes:

- Numeric accuracy is critical; a wrong offset can target the wrong hardware register.
- Several symbols intentionally alias the same offset, such as `mmCP_ME_RAM_RADDR` / `mmCP_ME_RAM_WADDR`, `mmCP_MES_IC_BASE_LO` / `mmCP_MES_MIBASE_LO`, and `ixSQ_INTERRUPT_WORD_*`. Consumers must understand whether aliases are semantic views of the same register.
- The file is likely generated or table-derived; manual edits are high risk unless synchronized with the source register specification.
- Repeated VF ranges, WGP/CU ranges, and per-block DIDT/CAC layouts are regular but not fully uniform, so automated assumptions should still validate actual defines.
- This chunk ends with `#endif`, but the opening guard and earlier register ranges are outside the provided view.
