# Research: sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_type_e610.h

Source group: `group-002523-0bcc00066040`
Grouped report: `Docs/researches/groups/group-002523-0bcc00066040_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ixgbe/ixgbe_type_e610.h`
- Purpose: E610-specific extension header that adds firmware-administered hardware definitions not covered by legacy `ixgbe` direct-register paths.
- Important symbols/configuration: NVM/flash metadata (`ixgbe_orom_info`, `ixgbe_nvm_info`, `ixgbe_netlist_info`, `ixgbe_bank_info`, `ixgbe_flash_info`); Admin Command Interface register definitions and opcodes in `enum ixgbe_aci_opc`; command payloads such as `ixgbe_aci_cmd_get_phy_caps`, `ixgbe_aci_cmd_set_phy_cfg`, `ixgbe_aci_cmd_get_link_status`, `ixgbe_aci_cmd_nvm`; runtime capability/state containers `ixgbe_hw_caps`, `ixgbe_hw_func_caps`, `ixgbe_hw_dev_caps`, `ixgbe_link_status`, `ixgbe_aci_info`.
- Dependencies: `linux/net/intel/libie/adminq.h` for `libie_aq_desc` and admin-queue error types; shared inclusion into `ixgbe_type.h` makes these structs part of `struct ixgbe_hw`.
- Integration role: E610 uses firmware-mediated control for PHY, link, GPIO, topology, and NVM flows. This header defines the on-wire/on-queue schema those flows serialize into, and it provides the extra capability/state fields consumed by E610-aware code.
- Risks: these structs are protocol definitions, so `__packed`, `__leXX`, and `__beXX` fields are non-negotiable. Opcode reuse is intentional but easy to mishandle (`0x0707` serves both write-activate and shadow-RAM dump contexts). Capability bitmaps span two 64-bit PHY type fields and numerous packed flags, so truncation or partial decoding would lose feature coverage.
- Study notes: focus on three clusters: ACI opcodes, PHY/link command payloads, and NVM/flash bank metadata. The `ixgbe_link_status` and `ixgbe_hw_caps` structs are the compact software-facing summaries of those firmware exchanges.
