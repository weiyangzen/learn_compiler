# Research: sources/bpf-next/drivers/platform/x86/intel/pmt/class.h

Source group: `group-003086-014eee9b502a`
Grouped report: `Docs/researches/groups/group-003086-014eee9b502a_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/pmt/class.h`
Purpose: Shared header for PMT class/feature drivers.

Important symbols/configuration:
- PMT access-type helpers: `ACCESS_BARID`, `ACCESS_LOCAL`, `GET_BIR()`, `GET_ADDRESS()`.
- Core structs: `telem_endpoint`, `intel_pmt_header`, `intel_pmt_entry`, `intel_pmt_namespace`.
- Public helpers: `pmt_telem_read_mmio()`, `intel_pmt_dev_create()`, `intel_pmt_dev_destroy()`, `intel_pmt_get_features()`.

Dependencies:
- Pulls in Intel VSEC, xarray, I/O, and the local `telemetry.h`.

Integration role:
- Defines the generic PMT device model shared by telemetry, discovery, and crashlog drivers.

Risks:
- `intel_pmt_entry` is multi-purpose and fairly stateful; feature drivers must populate fields in the expected order around `intel_pmt_dev_create()`.

Study notes:
- `intel_pmt_namespace` is the abstraction that lets each PMT feature plug into the generic class/device creation logic.
