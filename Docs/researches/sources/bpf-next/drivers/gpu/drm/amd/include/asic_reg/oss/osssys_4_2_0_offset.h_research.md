# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_offset.h

Source group: `group-001519-0aaff49c3137`
Grouped report: `Docs/researches/groups/group-001519-0aaff49c3137_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_2_0_offset.h`

- Purpose: generated register-offset header for OSSSYS 4.2.0. It maps symbolic register names to MMIO offsets within `addressBlock: osssys_osssysdec`, explicitly noting base address `0x4280`.
- Important symbols/configuration: every register has an `mm...` offset plus `..._BASE_IDX`. The layout is grouped by function: VMID LUTs and cookies (`0x0000`-`0x0027`), SEM request inputs (`0x0040`-`0x0043`), IH ring control/registers for ring0/1/2 (`0x0080` onward), IH control/status/perf/flood/debug space (`0x00c0` onward), SEM control/status/mailbox space (`0x0100` onward), and virtualization/remap/response registers (`0x0180` onward for IH, `0x01a0` onward for SEM). “LAST_PART” markers partition register regions.
- Dependencies: this file only provides addresses. Consumers need matching field-mask headers plus MMIO access infrastructure to make the values meaningful. The visible pairing risk is that this is 4.2.0-specific, while the provided mask header is 4.0-specific.
- Integration role: defines the stable numeric contract used by low-level driver code to read/write OSSSYS registers. It is especially relevant for hardware bring-up, interrupt-ring programming, virtualization support, mailbox routing, and diagnostic/perf paths.
- Risks: version specificity matters. Offsets are part of the hardware interface, so using a nearby but different IP revision can silently target the wrong register. Some registers visible here, such as `mmIH_DOORBELL_RETRY_CAM`, `mmIH_RETRY_CAM_ACK`, `mmIH_MEM_POWER_CTRL`, `mmSEM_MEM_POWER_CTRL`, `mmIH_INT_DROP_*`, and `mmSEM_RESP_UVD_1`, have no corresponding masks in the other prompt file, reinforcing that offset/mask headers must be matched by IP block version.
- Study notes: the `BASE_IDX` macros are all `0` in this excerpt, so the practical signal is the raw offset map. Read it as a memory map, not logic: this file tells you where each register lives, while semantics must come from the corresponding mask/field definitions and the driver code that uses them.
