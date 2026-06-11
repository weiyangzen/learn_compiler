# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cfg_regs.h

Source group: `group-001011-08abf3d91e42`
Grouped report: `Docs/researches/groups/group-001011-08abf3d91e42_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/tpc3_cfg_regs.h`
Purpose: auto-generated MMIO addresses for the main `TPC3_CFG` compute-configuration block.

Important symbols/configuration: mirrors the earlier CFG headers with 8 kernel tensor descriptors, 8 QM tensor descriptors, per-dimension size/stride/base-offset fields, kernel base/TID/SRF/config/message registers, execution control/status, interrupt control, cache and memory base settings, and MBIST registers.

Dependencies/integration role: per-instance address map for TPC3 compute programming. It is address-only and assumes external field definitions or hardcoded whole-register writes.

Risks: repeated descriptor structure remains the main source of programming error; there is no embedded indication of access width, reset value, or bit semantics; engine-control registers can stall or execute the core.

Study notes: the recurring CFG schema across TPC1/2/3 is a useful cue that driver code should be table-driven rather than hand-specialized per engine.
