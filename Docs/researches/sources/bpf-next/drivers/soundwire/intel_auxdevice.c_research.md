# Research: sources/bpf-next/drivers/soundwire/intel_auxdevice.c

Source group: `group-003298-371fe6ed51af`
Grouped report: `Docs/researches/groups/group-003298-371fe6ed51af_research.md`

## `sources/bpf-next/drivers/soundwire/intel_auxdevice.c`
- Purpose: Intel SoundWire manager driver on the auxiliary bus. It binds one link device, sets master ops, performs startup, handles wake events, and owns runtime/system PM transitions.
- Important symbols/config:
  - Module params: `sdw_md_flags` controls PM/multilink testing flags per link byte; `sdw_mclk_divider` overrides ACPI clock.
  - Device-number policy: wake-capable peripherals are identified either from firmware or `wake_capable_list` and assigned from a separate IDA range.
  - Property loading: `sdw_master_read_intel_prop()` reads Intel ACPI properties, including `intel-sdw-ip-clock`, `intel-quirk-mask`, and ACE2x timing properties.
  - `sdw_intel_ops` supplies core SoundWire master callbacks plus Intel-specific bank switch and optional BPT hooks.
  - Lifecycle: `intel_link_probe()`, `intel_link_startup()`, `intel_link_remove()`, PM callbacks, and `intel_link_process_wakeen_event()`.
- Dependencies/integration:
  - Sits between auxiliary-device enumeration (`intel_init.c`) and per-generation hw ops (`intel.h` dispatch).
  - Uses Cadence bus helpers, SoundWire core registration, runtime PM, and fwnode/ACPI property parsing.
- Risks:
  - `intel_prop_read()` ignores the return from `sdw_master_read_intel_prop()`, so Intel-specific property failures do not abort probe.
  - PM behavior is quirk-heavy: teardown vs bus-reset vs plain clock-stop paths are split across system and runtime suspend/resume.
  - Startup does not check the return of `intel_link_startup()` in `intel_init.c`; failures there would be easy to miss at the controller level.
- Study notes: this file is the operational center for Intel links once auxiliary devices exist. It is where generic SoundWire bus ops get connected to Intel Cadence hardware.
