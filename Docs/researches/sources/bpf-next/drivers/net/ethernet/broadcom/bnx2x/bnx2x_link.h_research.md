# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.h

Source group: `group-002407-ec4da8e26b18`
Grouped report: `Docs/researches/groups/group-002407-ec4da8e26b18_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.h`

Header for the `bnx2x` link-management layer. It defines the driver’s PHY/link control ABI: board/PHY constants, the callback-oriented `bnx2x_phy` interface, runtime input/output state (`link_params`, `link_vars`), DCBX/PFC/ETS configuration structs, and the public link-management entry points used by the rest of the driver.

Purpose and important symbols:
- PHY/media constants encode device addressing and module EEPROM layout: `DEFAULT_PHY_DEV_ADDR`, `E2_DEFAULT_PHY_DEV_ADDR`, `I2C_DEV_ADDR_A0/A2`, SFP EEPROM offsets/sizes, and media enums like `ETH_PHY_*`.
- Board-topology helpers classify supported hardware layouts from `params->num_phys`: `SINGLE_MEDIA_DIRECT`, `SINGLE_MEDIA`, `DUAL_MEDIA`.
- Firmware/MDIO packing macros (`FW_PARAM_*`, `FW_PARAM_SET`) define a compact bitfield contract for PHY address/type/MDIO control values.
- `struct bnx2x_phy` is the core polymorphic PHY descriptor. It carries static capabilities/config (`type`, `addr`, `flags`, preemphasis arrays, `supported`, `media_type`, `speed_cap_mask`) plus function pointers for init, status read, reset, loopback, LED control, firmware version formatting, and PHY-specific actions.
- `struct link_params` is the main caller-provided input/state bundle: requested duplex/flow/speed per logical config slot, shared-memory bases, switch/lane config, chip ID, feature bits, discovered PHY array, EEE mode, LED mode, multi-PHY config, and backpointer `bp`.
- `struct link_vars` is the output/live state bundle: PHY/MAC flags, link up status, negotiated speed/duplex/flow control, link/EEE status, interrupt mask, and periodic-event flags.
- DCBX-related structs (`bnx2x_nig_brb_pfc_port_params`, `bnx2x_ets_params`, `bnx2x_ets_cos_params`) define the traffic-management contract for PFC/ETS programming.

Dependencies and integration role:
- Depends on many external driver/platform definitions not shown here: `PORT_FEATURE_*`, `PORT_HW_CFG_*`, `u8/u16/u32`, and `struct bnx2x`.
- Integrates with shared-memory firmware configuration (`shmem_base`, `shmem2_base`, `link_attr_sync`), MDIO/I2C PHY access, GPIO-based PHY reset, SFP EEPROM reads, and MAC blocks (`EMAC`, `BMAC`, `UMAC`, `XMAC` via `mac_type`).
- Public APIs such as `bnx2x_phy_init`, `bnx2x_link_reset`, `bnx2x_link_update`, `bnx2x_phy_read/write`, `bnx2x_phy_probe`, `bnx2x_update_pfc`, and `bnx2x_ets_*` show this header sits at the boundary between higher-level driver flow and lower-level per-PHY implementations.

Risks and sharp edges:
- Heavy macro use and bitfield packing create silent misuse risk, especially `FW_PARAM_SET`, `LINK_CONFIG_IDX`, and EEE-mode bit semantics.
- `LINK_CONFIG_SIZE` is `MAX_PHYS - 1`; requested speed/duplex/flow arrays are not indexed by raw PHY index, so callers must honor `LINK_CONFIG_IDX`.
- Function-pointer design means partially initialized `bnx2x_phy` entries or wrong `flags/media_type` combinations can fail late at runtime.
- Several flags/features are sparse bit assignments with gaps; extending them requires care to avoid collisions with firmware/shared-memory conventions.
- SFP EEPROM offsets and DCBX COS limits are hardware-contract values; incorrect assumptions here would affect module parsing or QoS programming.

Study notes:
- Read this together with the `.c` implementations of `bnx2x_phy_probe`, `bnx2x_phy_init`, `bnx2x_link_update`, and the per-PHY callback implementations to see how `bnx2x_phy` instances are populated.
- Track the lifecycle: probe/populate `link_params.phy[]` -> initialize/reset PHYs -> update `link_vars` on interrupts -> apply PFC/ETS changes when link is up.
- The file is primarily an internal driver interface definition, so the most important thing to map is which code owns filling `link_params` and which code consumes `link_vars`.
