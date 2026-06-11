# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_dbgfs.c`
Debugfs lifecycle manager. `adf_dbgfs_init()/exit()` create/remove persistent per-device debugfs directories and config views; `adf_dbgfs_add()/rm()` manage non-persistent runtime files such as firmware counters, heartbeat, PM, CNV, and telemetry, only for PFs. Dependencies are the various debugfs feature modules and device naming from `adf_accel_devices.h`. Integration role: centralizes what survives device up/down transitions versus full device removal.
