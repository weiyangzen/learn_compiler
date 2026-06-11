# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_reg.h

Source group: `group-001791-72c1032e78a0`
Grouped report: `Docs/researches/groups/group-001791-72c1032e78a0_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_reg.h`
Purpose: large register-definition header for Radeon MMIO programming. It provides register offsets, bit masks, packet encodings, and generation-specific constants used across display, PM, memory controller, 2D/3D, CP, TV-out, GPIO/I2C, and PCIe paths.

Important symbols/configuration:
- Pulls in newer generation headers first: `r300_reg.h`, `r500_reg.h`, `r600_reg.h`, `evergreen_reg.h`, `ni_reg.h`, `si_reg.h`, `cik_reg.h`.
- Defines shared packet ABI helpers/macros such as `RADEON_CP_PACKET*`, `RADEON_CP_PACKET_GET_*`, `R100_CP_PACKET0_GET_REG`, `R600_CP_PACKET0_GET_REG`.
- Visible subsystems include display/CRTC timing, PLL/clock control, memory controller, bus/AGP/PCIe, overlay/video capture, 2D/3D engine state, command processor, and TV encoder.
- Many macros encode hardware bitfield semantics directly, making this header part of the driver’s low-level hardware ABI vocabulary.

Dependencies:
- Used by C sources that directly program registers or build command packets.
- Depends on included per-generation register headers for newer ASIC families.

Integration role:
- Centralizes symbolic names for hardware programming, reducing magic numbers across the driver.
- Acts as a compatibility layer across many Radeon generations in one place.

Risks:
- The file itself warns it was converted from `r128_reg.h` and “a full audit” is needed; that is a strong reliability caveat.
- Mixed-generation content and repeated macro names/redefinitions make it easy to use the wrong register/bit for a given ASIC.
- Because these are raw hardware constants, mistakes propagate directly into MMIO writes or command-stream encoding.

Study notes:
- Treat this as a shared hardware dictionary, not a coherent module.
- When tracing a runtime path, search for the specific register family you need rather than reading top-to-bottom.
- Pay attention to generation prefixes (`R200`, `R300`, `R600`, `RS400`, etc.); identical functional areas often have family-specific encodings.
