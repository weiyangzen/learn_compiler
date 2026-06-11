# Research: sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.c

Source group: `group-001693-9697536ff9fa`
Grouped report: `Docs/researches/groups/group-001693-9697536ff9fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/intel_pcode.c`
- Purpose: mailbox-based PCODE communication layer for reads, writes, requests, and dGPU initialization waits.
- Important symbols: `snb_pcode_read()`, `snb_pcode_write_timeout()`, `skl_pcode_request()`, `intel_pcode_init()`, parameterized helpers `snb_pcode_read_p()` / `_write_p()`, and the display-facing interface `i915_display_pcode_interface`.
- Dependencies/configuration: uses uncore forcewake-light register access, `sb_lock`, mailbox register defs, wait utilities from `i915_wait_util.h`, runtime PM wrappers, and generation-specific mailbox status decoding.
- Integration role: shared transport for GT/display subsystems that need firmware-mediated commands or status.
- Risks: mailbox access is serialized and timeout-sensitive; request logic retries aggressively and changes behavior under preemption disable; status decoding differs between gen6 and later.
- Study notes: the code separates raw mailbox transaction (`__snb_pcode_rw`) from higher-level request/ack protocols (`skl_pcode_request`). `intel_pcode_init()` is specifically for dGFX bring-up readiness.
