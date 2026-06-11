# Research: sources/bpf-next/drivers/scsi/aic94xx/aic94xx_scb.c

Source group: `group-003176-5cf88011176b`
Grouped report: `Docs/researches/groups/group-003176-5cf88011176b_research.md`

## `sources/bpf-next/drivers/scsi/aic94xx/aic94xx_scb.c`
Purpose: SCB completion handling for ESCBs and CONTROL PHY commands, PHY/port event translation into libsas notifications, control-PHY SCB construction, and default SCB timeout cleanup. Important symbols are `escb_tasklet_complete`, `asd_init_post_escbs`, `asd_build_control_phy`, `control_phy_tasklet_complete`, `asd_control_phy`, `asd_invalidate_edb`, and `asd_ascb_timedout`. Dependencies are the sequencer/done-list ABI from `aic94xx_sas.h`, register constants from `aic94xx_reg.h`, and libsas notification APIs; integration role is the bridge from hardware completions into libsas discovery/error events. Major risks: `get_lrate_mode()` can advertise a 6.0 Gbps negotiated rate while still hardcoding `maximum_linkrate_hw` to 3.0 Gbps; several paths read 16-bit values out of `status_block` via raw casts instead of unaligned helpers; and late completions after timeout are effectively dropped, with consistency depending on transaction-context bookkeeping.
