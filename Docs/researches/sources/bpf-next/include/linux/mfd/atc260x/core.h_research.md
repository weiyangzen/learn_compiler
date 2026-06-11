# Research: sources/bpf-next/include/linux/mfd/atc260x/core.h

Source group: `group-003774-7007ae947668`
Grouped report: `Docs/researches/groups/group-003774-7007ae947668_research.md`

## `sources/bpf-next/include/linux/mfd/atc260x/core.h`
- Purpose: common ATC260x MFD core contract shared by ATC2603A/2603C/2609A support.
- Important symbols: `enum atc260x_type`, `enum atc260x_ver`, and `struct atc260x` with regmap, IRQ chip, child-cell list, chip identity, revision register, and init-register table pointer.
- Dependencies/integration: directly includes the two variant register headers; depends on `regmap`, `mfd_cell`, and a custom `struct atc260x_init_regs` declared elsewhere. Exported functions `atc260x_match_device()` and `atc260x_device_probe()` are the common entry points for bus-specific glue.
- Risks: `ATC2603A` appears in the type enum even though only 2603C and 2609A headers are included here, so full variant handling depends on unseen code. The `regmap_mutex` pointer suggests custom locking outside normal regmap ownership, which can become subtle if multiple children share access.
- Study notes: this is the minimal architecture map for the ATC260x family: identify chip, choose regmap/IRQ config, then instantiate `cells`.
