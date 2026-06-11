# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_regs.h

Source group: `group-001656-b56168827c29`
Grouped report: `Docs/researches/groups/group-001656-b56168827c29_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dmc_regs.h`
- Purpose: register and event-ID catalog for main DMC and PIPEDMC hardware, including program memory layout, event-handler register blocks, flip-queue registers, wakelock registers, debug counters, and adaptive DCB control.
- Important symbols/configuration: `enum maindmc_event_id` and `enum pipedmc_event_id` provide firmware-visible event numbers used by `intel_dmc.c`. Address helpers like `DMC_PROGRAM()`, `DMC_EVT_CTL()`, `DMC_EVT_HTP()`, `_DMC_REG_MMIO_BASE()`, and `__PIPEDMC_REG_MMIO_BASE()` abstract main-vs-pipe register mapping across display generations.
- Dependencies: relies on `intel_display_reg_defs.h` macros and on enum values such as `PIPE_A`/`DMC_FW_MAIN`/`INTEL_FLIPQ_PLANE_3` being available from surrounding i915 headers.
- Integration role: this file is the ABI boundary between driver code and DMC firmware/hardware. `intel_dmc.c` consumes the event IDs and MMIO range definitions for firmware parsing and event fixups; other display code can use the pipe-DMC control and flip-queue register macros directly.
- Risks: the file contains many magic addresses and layout comments that must stay perfectly aligned with hardware and firmware expectations. There are visible macro hazards: `PIPEDMC_FPQ_LINES_TO_W1` and `PIPEDMC_FPQ_LINES_TO_W2` expand `(pipe)` without taking `pipe` as a macro parameter, which would break if used as written. A lot of helper math assumes enum ordering and even/odd pipe pairing.
- Study notes: separate this into four mental blocks: event IDs, generic DMC event-handler/program helpers, PIPEDMC runtime/flip-queue registers, and wakelock/DCB/debug support. The MMIO-range constants near the middle are especially relevant to firmware sanity checking in `intel_dmc.c`.
