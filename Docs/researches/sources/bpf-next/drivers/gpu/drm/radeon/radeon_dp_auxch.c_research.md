# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_dp_auxch.c

Source group: `group-001789-86fc15e1991e`
Grouped report: `Docs/researches/groups/group-001789-86fc15e1991e_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_dp_auxch.c`
- Purpose: Implements native DisplayPort AUX channel transfers for Radeon hardware.
- Important symbols/configuration: `radeon_dp_aux_transfer_native()`; AUX status/error macros `AUX_RX_ERROR_FLAGS`, `AUX_SW_REPLY_GET_BYTE_COUNT`, `BARE_ADDRESS_SIZE`; `aux_offset[]` maps AUX engine instances to register blocks.
- Dependencies: `drm_dp_aux` messaging, Radeon I2C channel object layout (`struct radeon_i2c_chan`), MMIO register access, and NID register definitions from `nid.h`.
- Integration role: Supplies the low-level transaction backend for DP AUX/I2C-over-AUX traffic used by display detection/training code elsewhere.
- Risks: Hard limit of `msg->size <= 16`; polled completion loop can time out after ~1000 short sleeps; engine selection comes from `chan->rec.i2c_id & 0xf`, so invalid channel metadata would misaddress registers. Error handling maps many hardware faults to generic `-EIO`.
- Study notes: The function explicitly switches the GPIO pad into AUX mode, writes the framed request byte-by-byte, polls for `AUX_SW_DONE`, then decodes reply/ACK. Good file for understanding raw AUX HW protocol packing.
