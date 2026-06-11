# Research: sources/bpf-next/drivers/platform/x86/intel/telemetry/pltdrv.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/pltdrv.c`
Platform backend for the legacy telemetry core, using SCU IPC for IOSS and P-unit IPC for PSS to configure event collections, read SSRAM snapshots, and control trace verbosity. Key logic is in `telemetry_setup_*evtconfig()`, `telem_evtlog_read()`, and the `telm_pltops` callbacks registered through `telemetry_set_pltdata()`; dependencies are Intel PMC/SCU/P-unit subsystems plus static APL/GLK event maps. Risks/study notes: event setup updates IOSS and PSS sequentially without rollback, sample period defaults are hardcoded, and shared global `telm_conf` ties the backend to one active platform configuration.
