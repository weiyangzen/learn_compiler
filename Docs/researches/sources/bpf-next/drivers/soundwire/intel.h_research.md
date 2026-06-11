# Research: sources/bpf-next/drivers/soundwire/intel.h

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel.h`
- Purpose: local Intel SoundWire header defining per-link state, vendor property structs, MMIO helpers, hw-op dispatch wrappers, and shared bus-management prototypes.
- Important symbols/config:
  - `struct sdw_intel_link_res` is the central per-link resource bundle: MMIO windows, interrupt, shared SHIM lock/mask, platform ops, link mask, `hdac_bus`, etc.
  - `struct sdw_intel` embeds `struct sdw_cdns`, link instance, startup flag, BPT context, and optional debugfs dentry.
  - `struct sdw_intel_prop` holds ACE2x vendor-specific timing/clock-stop fields.
  - Wrapper macros/functions: `SDW_INTEL_CHECK_OPS`, `SDW_INTEL_OPS`, `sdw_intel_*()` inline dispatchers.
- Dependencies/integration:
  - Bridges generic drivers to generation-specific `sdw_intel_hw_ops`.
  - Shared by classic Intel, ACE2x, auxdevice, and init code.
- Risks:
  - Many wrappers silently return `-ENOTSUPP` or `false`; callers must handle missing hw hooks correctly.
  - `link_res` centralizes shared state across links, so invalid lifetime/ownership would affect most code paths.
- Study notes: read this first to understand what state every Intel source file expects and which operations are generation-overridable.
