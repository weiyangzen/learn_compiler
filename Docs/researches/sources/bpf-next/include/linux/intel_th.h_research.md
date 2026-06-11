# Research: sources/bpf-next/include/linux/intel_th.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/intel_th.h`
Purpose: buffer-sink registration API for Intel Trace Hub MSC/MSU.  
Important symbols: MSC mode enum, `struct msu_buffer` callback table, registration/unregistration, window unlock, and module helper macro.  
Dependencies/integration: sink drivers plug into Trace Hub buffer assignment/allocation/activation lifecycle using scatter-gather windows.  
Risks/study notes: callback contract is stateful and hardware-coupled; `ready()` must coordinate with `intel_th_msc_window_unlock()` to return locked windows to hardware.
