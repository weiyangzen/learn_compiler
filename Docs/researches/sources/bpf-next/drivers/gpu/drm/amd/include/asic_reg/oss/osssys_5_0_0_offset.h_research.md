# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_5_0_0_offset.h

Source group: `group-001521-ac28f973e6be`
Grouped report: `Docs/researches/groups/group-001521-ac28f973e6be_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_5_0_0_offset.h`
Purpose: register offset map for the `osssys_5_0_0` block. It assigns MMIO register indices (`mm...`) and `BASE_IDX` values for IH and SEM sub-blocks, with the header comment noting base address `0x4280`.

Important symbols/configuration:
- `mmIH_VMID_*`, `mmIH_COOKIE_*`, `mmIH_RB_*`, `mmIH_CNTL*`, `mmIH_STATUS`, `mmIH_*_FLOOD_*`, `mmIH_CLIENT_CFG*`, `mmIH_INT_DROP_*`, `mmIH_MMHUB_CNTL`: offsets for the main IH interrupt subsystem.
- Multiple ring instances are visible: base ring plus `RING1` and `RING2`, with corresponding VF/flood status registers.
- `mmSEM_*`: separate offset space for SEM registers, including mailbox, clock, perfmon, violation logs, MMHUB control, response routing, and remap tables.
- `*_BASE_IDX` is always `0` in this file, so the meaningful information here is the per-register offset ordering and block partitioning.

Dependencies:
- Intended to pair with matching shift/mask headers and low-level MMIO access code.
- Version-specific to `5_0_0`; it should not be mixed with field headers from other revisions unless the consumer explicitly knows the layouts match.

Integration role:
- Provides the address layer beneath the field macros: driver code will select a register by `mm...` offset, then use separate mask/shift constants to encode/decode individual bits.
- The file captures block structure explicitly: IH tables and ring control first, then status/debug, then SEM, then virtualization/remap/configuration registers.

Risks:
- Offset headers are brittle version contracts; an incorrect include can redirect writes to the wrong hardware register with no compile-time signal.
- Presence of `RING2` and extra VF status registers here, compared with other revisions, means cross-version assumptions about ring count or feature presence are unsafe.
- `BASE_IDX` being uniformly zero may tempt callers to ignore it entirely; if other blocks use nonzero indices, generic register-access code must still preserve the abstraction.

Study notes:
- Best read as an address catalog. Follow the numeric ranges to understand subsystem clustering: LUT/cookie tables, ring control, status/diagnostics, SEM block, then virtualization/configuration.
- When correlating with behavior, first resolve the `mm...` offset from this file, then consult the matching `*_sh_mask.h` field definitions for bit layout.
