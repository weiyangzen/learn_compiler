# Research: sources/bpf-next/drivers/thermal/intel/intel_hfi.h

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_hfi.h`
Small interface header that turns HFI support into no-op inline stubs unless `CONFIG_INTEL_HFI_THERMAL` is enabled. Its integration role is to let interrupt/hotplug code call `intel_hfi_*()` unconditionally; there is little logic here beyond the config gate, so study it mainly as the contract surface for `therm_throt.c`.
