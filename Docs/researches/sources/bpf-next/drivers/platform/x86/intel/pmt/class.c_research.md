# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/class.c

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/class.c`
Purpose: Core PMT class driver. It creates `/sys/class/intel_pmt/...` devices, maps PMT regions, exposes common metadata and binary read/mmap access, and handles early-client quirks in address calculation.

Important symbols/configuration:
- `intel_pmt_class`: exported class object with common sysfs groups.
- `intel_pmt_is_early_client_hw()`: checks VSEC quirk flag.
- `pmt_telem_read_mmio()`: generic MMIO telemetry read path with callback override and special aligned-64-bit path for `GUID_SPR_PUNIT`.
- `intel_pmt_dev_create()` / `intel_pmt_dev_destroy()`: generic entry lifecycle.
- `intel_pmt_populate_entry()`: resolves PMT base address for `ACCESS_LOCAL` vs `ACCESS_BARID`.

Dependencies:
- Depends on Intel VSEC auxiliary devices, xarray IDs, sysfs bin attributes, and `telemetry.h` callbacks/types.
- Used by telemetry/crashlog/discovery PMT subdrivers.

Integration role:
- Common substrate all PMT feature drivers build upon.
- Indirect dependency of PMC SSRAM/telemetry support because PMC uses PMT endpoints registered through this stack.

Risks:
- Early-client `ACCESS_LOCAL` handling searches PCI BARs heuristically; if the discovery resource is not within any BAR as expected, entry creation fails.
- `intel_pmt_read()` trusts the decoded region layout and directly forwards MMIO reads.

Study notes:
- This file handles generic PMT region exposure; feature-specific drivers only decode their discovery headers and optionally add extra sysfs.
- The class exposes metadata attributes `guid`, `size`, and `offset`, except for discovery devices where visibility is suppressed.
