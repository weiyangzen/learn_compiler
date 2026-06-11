# Research: sources/bpf-next/drivers/hwtracing/intel_th/gth.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/gth.c`
- Driver for the Global Trace Hub switch device. Owns output-port programming, master-to-port routing, trace start/stop/switch sequences, host-mode detection, and sysfs for `outputs/*` and `masters/*`.
- Important symbols: `struct gth_device`, `struct gth_output`; low-level register helpers `gth_output_set/get`, `gth_smcfreq_set/get`, `gth_master_set`; switch ops `intel_th_gth_assign/unassign/prepare/enable/disable/trig_switch/set_output`.
- Dependencies/integration: consumes resources from core-created `gth` subdevice; calls back into core via `intel_th_output_enable()` to instantiate matching outputs; uses `intel_th_output` descriptors and capability flags from `intel_th_drvdata`.
- Risks/study notes: port/master state is software-shadowed under `gth_lock` and must stay coherent with hardware writes; `intel_th_gth_reset()` bails out if `SCRPD_DEBUGGER_IN_USE`, flipping to host mode; sysfs allows direct register mutation, so PM + lock coverage matters.
