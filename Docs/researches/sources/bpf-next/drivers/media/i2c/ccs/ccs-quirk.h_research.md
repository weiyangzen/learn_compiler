# Research: sources/bpf-next/drivers/media/i2c/ccs/ccs-quirk.h

Source group: `group-002132-967440d3089d`
Grouped report: `Docs/researches/groups/group-002132-967440d3089d_research.md`

## `sources/bpf-next/drivers/media/i2c/ccs/ccs-quirk.h`
- Declares the quirk callback interface used to specialize the otherwise generic driver.
- `struct ccs_quirk` exposes hooks for limit patching, power-on/post-stream transitions, PLL flag injection, generic init, and register-access interception. The `reg_access` hook can rewrite the register/value pair or suppress normal I/O via `-ENOIOCTLCMD`.
- Important convenience macros: `ccs_call_quirk()` safely dispatches optional hooks; `ccs_needs_quirk()` checks quirk flags; `CCS_QUIRK_FLAG_8BIT_READ_ONLY` advertises special read handling.
- Integration role: included by `ccs.h`; consumed heavily by `ccs-core.c` and `ccs-reg-access.c`.
- The header also exports the module-specific quirk objects defined in `ccs-quirk.c`.
- Risks/study notes: the callback surface is broad enough to alter live register semantics, so quirk implementations effectively participate in the driver’s ABI and error model.
