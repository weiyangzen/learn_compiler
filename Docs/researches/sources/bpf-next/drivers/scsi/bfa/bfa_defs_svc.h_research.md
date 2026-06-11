# Research: sources/bpf-next/drivers/scsi/bfa/bfa_defs_svc.h

Source group: `group-003182-bbbc424da1df`
Grouped report: `Docs/researches/groups/group-003182-bbbc424da1df_research.md`

## `sources/bpf-next/drivers/scsi/bfa/bfa_defs_svc.h`
- Purpose: service-layer definitions for IOCFC configuration, interrupt coalescing, firmware statistics, QoS/BBCR attributes, port config/attrs/stats, LUN masking, CEE/DCBX data, AEN queue entries, and initiator IO profiling/statistics.
- Important symbols/config: `struct bfa_iocfc_cfg_s` and `struct bfa_iocfc_intr_attr_s` are the key IOCFC control schemas used directly by core code; `BFA_IOCFC_INTR_DELAY`, `BFA_IOCFC_INTR_LATENCY`, `BFA_IOCFC_PATHTOV_MAX`, and `BFA_IOCFC_QDEPTH_MAX` are notable tuning bounds/defaults; `struct bfa_port_attr_s` and `struct bfa_fw_stats_s` aggregate a large portion of runtime telemetry.
- Dependencies: includes `bfa_defs.h`, `bfa_fc.h`, and `bfi.h`.
- Integration role: this is the shared schema layer between the core IOCFC implementation, port/FCP/FCS services, and firmware message/config structures.
- Risks: mixes host-endian and `__be16`/packed fields heavily; `MAX_LUN_MASK_CFG` is defined twice with the same value in this file, which is harmless now but a maintenance hazard; many config/stat structs are effectively ABI contracts with firmware or management tooling.
- Study notes: map `bfa_iocfc_cfg_s` to how `bfa_core.c` uses it, then scan port/QoS/LUN-mask structs to see which runtime knobs and stats are surfaced upward.
