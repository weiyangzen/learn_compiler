# Research: sources/bpf-next/drivers/soundwire/intel_ace2x_debugfs.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_ace2x_debugfs.c`
- Purpose: ACE2x-specific debugfs register dump and runtime data-mode overrides.
- Important symbols/config:
  - `intel_reg_show()` dumps generic SHIM2 registers, vendor-specific SHIM registers, wake registers, `ACTMCTL`, and optional microphone privacy register `PVCCS`.
  - `intel_set_m_datamode()` / `intel_set_s_datamode()` mirror the classic Intel debug knobs and taint the kernel.
  - Public entry points: `intel_ace2x_debugfs_init()` / `intel_ace2x_debugfs_exit()`.
- Dependencies/integration:
  - Consumed via `intel.h` wrappers and wired into `sdw_intel_lnl_hw_ops`.
  - Reuses Cadence debugfs init.
- Risks:
  - Uses a fixed-size text buffer and raw register dumps; useful for diagnostics but not concurrency-safe against hardware state changes.
  - Runtime data-mode mutation bypasses normal stream setup rules.
- Study notes: this is mostly a generation-specific replacement for the debugfs block embedded in `intel.c`.
