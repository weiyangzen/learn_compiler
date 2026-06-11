# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.h

Source group: `group-001665-2e90f9be8e12`
Grouped report: `Docs/researches/groups/group-001665-2e90f9be8e12_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pps.h`
- Purpose: public PPS API and locking macro definitions for the rest of i915 display code.
- Important symbols/configuration: `with_intel_pps_lock` macro, public VDD/panel/backlight operations, init/reset/setup helpers, VLV-specific pipe helpers, debugfs hookup, and `assert_pps_unlocked`.
- Dependencies: relies on forward declarations and the `ref_tracker` lock/wakeref pairing.
- Integration role: centralizes how callers enter PPS critical sections and invoke panel power sequencing operations.
- Risks: the `_unlocked` variants are intentionally low-level and require strict mutex/ordering discipline; misuse would be hard to debug because state spans MMIO bits, workqueues, and wakerefs.
- Study notes: the macro-based lock wrapper is important because it encodes the required power-domain get/put around the mutex.
