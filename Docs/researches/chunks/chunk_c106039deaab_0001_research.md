# Chunk Research: chunk_c106039deaab_0001

Source path: `sources/linux/drivers/net/ethernet/broadcom/bnx2x/bnx2x_link.c`
Line range: 1-8683

## Scope

This chunk is the opening and majority of Broadcom/QLogic bnx2x link-management implementation. It defines local register helper routines, link-flap avoidance checks, GPIO/EPIO pin handling, ETS/PFC programming, EMAC/BMAC/UMAC/XMAC setup, CL22/CL45 MDIO access, EEE setup and resolution, internal SerDes/XGXS/Warpcore configuration, link status synchronization, interrupt-driven link update, and the beginning of external PHY and SFP+ module support through the first line of `bnx2x_sfp_module_detection`.

The chunk is executable driver code, not a declaration-only header. It directly mutates device registers, PHY registers, shared-memory mailboxes, SFP module power/laser pins, and `link_params`/`link_vars` fields.

## APIs and Entry Points

- Public or externally visible functions defined in this range:
  - `bnx2x_ets_disabled()`, `bnx2x_ets_e3b0_config()`, `bnx2x_ets_bw_limit()`, and `bnx2x_ets_strict()` configure traffic-class arbitration and ETS/WFQ/strict-priority state.
  - `bnx2x_update_pfc()` applies PFC/pause state to NIG and the active MAC.
  - `bnx2x_phy_read()` and `bnx2x_phy_write()` expose CL45 PHY register access by PHY address.
  - `bnx2x_link_status_update()` synchronizes driver `link_vars` from MCP/shared-memory link status.
  - `bnx2x_get_ext_phy_fw_version()` formats external PHY firmware/SPIROM versions.
  - `bnx2x_set_led()` programs internal/external PHY LEDs and NIG/EMAC LED registers.
  - `bnx2x_test_link()` probes physical link state directly from internal and external PHYs.
  - `bnx2x_link_update()` is the main link-interrupt path that reads PHY status, selects active media, programs MAC/PBF/NIG state, updates MCP shared memory, and reports AFEX link changes.
  - `bnx2x_ext_phy_hw_reset()` toggles the common external PHY reset GPIO.
  - `bnx2x_read_sfp_module_eeprom()` is the public SFP EEPROM reader used by ethtool and internal SFP logic.

- Important static callbacks and helpers later referenced through `struct bnx2x_phy` callback fields:
  - Internal PHY/Warpcore: `bnx2x_warpcore_config_init()`, `bnx2x_warpcore_read_status()`, `bnx2x_warpcore_link_reset()`, `bnx2x_set_warpcore_loopback()`, `bnx2x_xgxs_config_init()`, `bnx2x_link_settings_status()`, `bnx2x_int_link_reset()`.
  - External PHYs visible in this chunk: `bnx2x_8073_config_init()`, `bnx2x_8073_read_status()`, `bnx2x_8073_link_reset()`, `bnx2x_8705_config_init()`, `bnx2x_8705_read_status()`, and `bnx2x_8727_specific_func()`.
  - SFP helpers: `bnx2x_sfp_set_transmitter()`, `bnx2x_get_edc_mode()`, `bnx2x_verify_sfp_module()`, `bnx2x_wait_for_sfp_module_initialized()`, `bnx2x_power_sfp_module()`, and limiting-mode setters for BCM8726/8727/Warpcore.

- Local macro API:
  - `CL22_WR_OVER_CL45()` and `CL22_RD_OVER_CL45()` map Clause 22 bank/register accesses through the PHY default CL45 MDIO device.
  - Shortcut macros alias NIG interrupt bits, GP speed encodings, link-status speed encodings, SFP EEPROM offsets, EDC modes, ETS constants, and Warpcore TX tap/driver encodings.

## Control Flow

- Early setup helpers perform read-modify-write register operations:
  - `bnx2x_bits_en()` and `bnx2x_bits_dis()` read a GRC register, set or clear bits, write the result, and return it.
  - `bnx2x_check_lfa()` validates link-flap-avoidance eligibility by comparing requested link configuration against MFW-saved LFA fields and EEE state. It clears a DCC-related no-LFA marker before returning a failure code.
  - GPIO/EPIO helpers translate board pin configuration values into `bnx2x_set_gpio()`, `bnx2x_get_gpio()`, or MCP GP output/input register accesses.

- ETS/PFC control is split by chip generation and hardware block:
  - E2/E3A0 uses older NIG/PBF arbitration register layouts. E3B0 uses separate NIG and PBF per-COS maps, credit weights, credit upper bounds, strict priority bitmaps, and BW validation.
  - `bnx2x_ets_e3b0_config()` validates the number of COS entries, computes total BW, programs BW weights and strict priority ordering, then maps COS entries to WFQ or strict clients.
  - PFC updates first modify shared-memory link status, then update NIG/BRB pause/PFC routing, and finally touch XMAC/BMAC/EMAC registers only if link is currently up.

- MAC programming follows speed and chip-family decisions:
  - E3/Warpcore links use UMAC below 10G and XMAC at 10G or above.
  - E1/E2 links use EMAC below 10G and BMAC at 10G.
  - Link-down flow disables LEDs, drains NIG egress, disables EMAC or XMAC/UMAC RX/TX, clears EEE active bits, and writes the down status to shared memory.
  - Link-up flow sets link status bits, chooses and enables the MAC, programs PBF on E1, enables EEE LPI assertion when negotiated and requested, updates MCP/shared-memory status, and checks half-open connections for PHYs with TX-error detection.

- MDIO and sideband access:
  - CL22 access temporarily clears `EMAC_MDIO_MODE_CLAUSE_45`, issues a command, polls up to 50 times, restores mode, and returns `-EFAULT` on timeout.
  - CL45 access issues an address phase and a data phase, with E3/E2 workaround flags (`FLAGS_MDC_MDIO_WA*`, `FLAGS_DUMMY_READ`) altering MDIO clock/status behavior.
  - E3 BSC/I2C access selects the SFP I2C mux pins, programs MCP IMC command registers, polls with 10 ms timeouts, and reads up to four 32-bit data registers with big-endian adjustment.

- EEE flow:
  - `bnx2x_eee_initial_config()` records supported/requested EEE bits in `vars->eee_status` and programs the idle timer from either override bits or NVRAM power mode.
  - `bnx2x_eee_advertise()` writes local EEE advertisement and marks advertised modes in shared-memory status.
  - `bnx2x_eee_an_resolve()` compares local and link-partner EEE advertisements and marks EEE active only when the negotiated EEE capability matches the current link speed.

- Internal PHY flow:
  - SerDes/XGXS setup resets internal cores, sets AER/lane mapping, computes IEEE pause advertisement, selects SGMII versus XGXS mode, and configures CL37/CL73/BAM or forced speeds.
  - Warpcore setup determines lane from path/port swap registers, configures KR/KR2/XFI/SFI/SGMII/DXGXS modes based on shared hardware config and requested speed, handles 20G dual-lane modes, sets TX FIR/driver values, and starts/stops KR2 link-attribute synchronization.
  - Warpcore runtime recovery periodically resets a KR lane and restarts autoneg while `vars->rx_tx_asic_rst` retries remain.

- Link state flow:
  - `bnx2x_link_status_update()` is a synchronization path from MCP shared memory into `vars`, media types, AEU mask, PFC feature flag, and link-attribute sync.
  - `bnx2x_link_initialize()` initializes the internal PHY first when needed, then initializes external PHYs according to media selection and loopback mode, and clears pending NIG status bits.
  - `bnx2x_link_update()` is the interrupt path. It reads all external PHY statuses into temporary `link_vars`, selects the active external PHY by `bnx2x_phy_selection()`, reads the internal PHY status, detects internal/external speed mismatches, optionally initializes the internal PHY after an external link-up, computes final `vars->link_up`, acknowledges NIG interrupt sources, updates hardware for up/down, increments `link_change_count`, and notifies firmware when AFEX support is enabled.

- External PHY/SFP flow in this chunk:
  - BCM8073/8727 shared ROM boot code resets embedded microcode, polls firmware version/message registers, and saves SPIROM version.
  - BCM8073 init powers the PHY, configures LASI, pause advertisement, polarity, BAM, 2.5G/10G advertisements, optional SNR workarounds, FEC advertisement, and autoneg restart. Its read-status path clears LASI/PCS statuses, applies XAUI and SNR workarounds, derives 1G/2.5G/10G line speed, resolves flow control, and marks link-partner capabilities.
  - BCM8705 init resets the PHY and writes PMA/WIS setup registers; status reads LASI, signal detect, and PMA status before reporting a 10G link.
  - SFP handling reads EEPROM via BCM8726, BCM8727/8722, or direct Warpcore/BSC paths, classifies copper/passive/active/1G/10G modules, updates media type in shared memory, asks firmware to verify module qualification, toggles TX laser and power pins, controls module-fault LEDs, and sets PHY limiting/EDC mode.

## State and Data Model

- `struct link_params` is the controlling input/state object. This chunk reads chip identity, port/path, shared-memory bases, `feature_config_flags`, `loopback_mode`, `multi_phy_config`, lane configuration, MAC address, EEE requested mode, per-link requested speed/duplex/flow-control arrays, and the `phy[]` array of internal/external PHY descriptors.
- `struct link_vars` is the live link result. This chunk writes `link_status`, `link_up`, `phy_link_up`, `phy_flags`, `line_speed`, `duplex`, `flow_ctrl`, `mac_type`, `eee_status`, `ieee_fc`, `aeu_int_mask`, `rx_tx_asic_rst`, and KR2 recovery/runtime fields.
- `struct bnx2x_phy` entries carry PHY type, address, MDIO controller base, default MDIO devad, supported/speed-cap masks, requested speed/duplex/flow control, media type, preemphasis arrays, callback pointers, flags, firmware version address, and format callback.
- Hardware state is mutated through `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `REG_WR_DMAE`, `EMAC_RD`, `EMAC_WR`, CL22/CL45 MDIO helpers, GPIO helpers, and firmware commands. Important blocks include NIG, PBF, EMAC, BMAC, UMAC, XMAC, MCP IMC/BSC, MISC reset/LCPLL/CPMU, PMA/PCS/AN/WC PHY register spaces, and shared-memory regions.
- Shared firmware-visible state is updated in `shmem_region.port_mb[].link_status`, `dev_info.port_hw_config[].media_type`, `shmem2_region.eee_status[]`, `link_attr_sync[]`, and `link_change_count[]`.
- SFP module state is represented by EEPROM bytes, `phy->media_type`, `phy->req_line_speed`, `phy->flags & FLAGS_SFP_NOT_APPROVED`, `params->link_attr_sync` SFP compatibility bits, TX laser pins, power-disable pins, module-fault LED pins, and EDC/limiting-mode PHY registers.

## Dependencies

- Included headers: Linux kernel, errno, PCI, netdevice, delay, ethtool, mutex, plus local `bnx2x.h` and `bnx2x_cmn.h`. Many types and constants used here come indirectly from `bnx2x_link.h` and broader bnx2x register/shared-memory headers included by those local headers.
- Hardware access macros and helpers are external to this chunk: `REG_RD`, `REG_WR`, `REG_RD_DMAE`, `REG_WR_DMAE`, `EMAC_RD`, `EMAC_WR`, `SHMEM2_RD`, `SHMEM2_HAS`, `DP`, `netdev_err`, `bnx2x_set_gpio()`, `bnx2x_get_gpio()`, `bnx2x_fw_command()`, and chip predicates such as `CHIP_IS_E3B0()`, `USES_WARPCORE()`, `SINGLE_MEDIA_DIRECT()`, and `DUAL_MEDIA()`.
- Register constants are from bnx2x-generated hardware definitions: NIG, PBF, EMAC, BMAC, UMAC, XMAC, MCP, MISC, CPMU, MDIO PMA/PCS/AN/WC, shared hardware config, link status, EEE status, and port feature config.
- Link policy depends on firmware/NVRAM shared memory contracts for requested speed/duplex/flow-control, board pin mappings, SFP control pins, media type synchronization, optical-module verification support, and link-attribute sync.
- The callback model depends on `struct bnx2x_phy` initialization later in the file. This chunk defines many callback functions but does not yet show the static `phy_*` objects that bind them to PHY types.

## Risks

- Many routines program hardware with literal register values and timing delays. Incorrect ordering, missing readback, or changing constants can break link bring-up on specific PHY revisions.
- `bnx2x_bsc_read()` accepts `xfer_cnt` but then overwrites it with `16 - lc_addr`; callers rely on aligned reads and post-copy slicing. This is subtle and could surprise future changes.
- Several polling loops return `-EINVAL`, `-EFAULT`, or continue after logging. Error propagation is inconsistent; some callers ignore helper return values and continue hardware programming.
- `bnx2x_ets_e3b0_get_total_bw()` mutates requested BW from 0 to 1 to avoid a no-credit state, so the input configuration object is not purely read-only despite being treated as policy input.
- Active media selection in `bnx2x_link_update()` is sensitive to dual-PHY policy and can intentionally disable TX on the second PHY. A stale or wrong `multi_phy_config` can force link down or select the wrong external PHY.
- Flow-control resolution is split across internal, external, CL37, CL73, direct, and SGMII paths. Misclassified media or incomplete autoneg status can produce an incorrect `vars->flow_ctrl`.
- EEE state crosses NVRAM modes, driver override bits, PHY advertisements, CPMU registers, MAC EEE registers, and shared memory. A timer value of zero is valid for disabled EEE but invalid for forced LPI output mode.
- SFP module detection and verification can change `phy->req_line_speed` after initial requested settings, including forcing 1G for non-10G-compliant modules. Later code must re-read requested speed after SFP inspection.
- The chunk contains callbacks and forward calls to functions whose definitions are outside the requested range or later in the file. Local reasoning about those paths is incomplete at this boundary.
- The requested line range ends in the middle of the declaration of `bnx2x_sfp_module_detection`, so this chunk is not independently parseable as a complete C fragment.

## Unresolved Cross-Chunk References

- `bnx2x_sfp_module_detection()` begins at line 8683, but its parameters, body, return behavior, and callers' full effects continue after this chunk.
- Later SFP interrupt handling (`bnx2x_handle_module_detect_int()`), TX fault masking/detection, BCM8706/8726/8727 full config/read-reset logic, 848xx/54618SE/7101 PHY handlers, `phy_*` static callback tables, PHY population/probe/init/reset/common-init functions, periodic link maintenance, fan failure detection, and final half-open/SFP fault/KR2 recovery routines are outside this range.
- The forward declaration `bnx2x_check_half_open_conn()` is used in `bnx2x_update_link_up()` but its definition is outside this chunk, so the exact remote-fault/half-open policy is unresolved here.
- The Warpcore/SFP helpers in this chunk call `bnx2x_sfp_module_detection()` before its body is visible, so module approval, EDC application, transmitter behavior, and error handling are only partially visible.
- `bnx2x_phy_selection()` is called in initialization and link-update media selection but is defined later in the file; only its expected selection enum values are inferable here.
- Static `struct bnx2x_phy` instances that assign this chunk's callbacks are outside the range, so exact PHY type-to-callback binding must be confirmed in a later chunk.
