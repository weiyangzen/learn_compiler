## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ethtool.c`
- Purpose: implements the driver’s `ethtool_ops`, exposing stats, link settings, pause/coalesce/ring/channel tuning, RSS, timestamping capabilities, module EEPROM info, and self-tests to userspace.
- Important symbols: `xgbe_gstring_stats` maps ethtool stat names to offsets inside `struct xgbe_prv_data`; `xgbe_ethtool_ops` is the exported dispatch table; helpers like `xgbe_set_link_ksettings`, `xgbe_set_coalesce`, `xgbe_set_ringparam`, and `xgbe_set_channels` enforce runtime policy.
- Dependencies/config: relies on `pdata->hw_if`, `pdata->phy_if`, `pdata->ext_stats`, RSS state (`rss_key`, `rss_table`), PTP presence (`ptp_clock`), and self-test hooks from `xgbe-selftest.c`. Uses ethtool link-mode macros (`XGBE_SET_ADV`, `XGBE_LM_COPY`) heavily.
- Integration role: this is the userspace control surface for many lower layers. Successful `set_*` calls feed directly into PHY autoneg reconfiguration, DMA interrupt coalescing, RSS programming, and device restarts (`xgbe_restart_dev`, `xgbe_full_restart_dev`).
- Risks: stats reading assumes mapped offsets are `u64`-readable from `pdata`; invalid struct layout changes would silently corrupt output. Several setters restart or reconfigure live hardware, so race handling depends on deeper driver code. `tx_usecs` is forced nonzero and rounded to jiffy granularity, which may surprise callers but is surfaced via `extack`.
- Study notes: channel accounting distinguishes combined vs rx-only/tx-only queues; ring sizes are rounded down to powers of two; advertised pause bits are encoded via `Pause`/`Asym_Pause` toggling rather than direct boolean assignment.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-hwtstamp.c`
- Purpose: manages hardware timestamp register programming, timestamp extraction, and netdev hwtstamp settings for the MAC/PTP block.
- Important symbols: `xgbe_update_tstamp_time`, `xgbe_update_tstamp_addend`, `xgbe_set_tstamp_time`, `xgbe_get_tstamp_time`, `xgbe_get_tx_tstamp`, `xgbe_get_rx_tstamp`, `xgbe_set_hwtstamp_settings`, and `xgbe_init_ptp`.
- Dependencies/config: depends on MAC timestamp registers (`MAC_TSCR`, `MAC_STSUR`, `MAC_TXSSR`, etc.), variant flags in `pdata->vdata` (`tx_tstamp_workaround`, `tstamp_ptp_clock_freq`), `pdata->tstamp_lock`, and PTP clock rate `pdata->ptpclk_rate`.
- Integration role: provides the register-level implementation used by the PTP clock layer (`xgbe-ptp.c`) and by the TX/RX data path when attaching timestamps to SKBs.
- Risks: busy-wait loops use fixed retry counts and only log on timeout, so partial hardware hangs could degrade timestamp correctness without escalating. `xgbe_update_tstamp_time` checks `if (count < 0)` after a pre-decrement loop, which looks suspicious because the terminating zero case will not satisfy that test.
- Study notes: RX timestamp extraction is from context descriptors only; TX handling keeps at most one in-flight timestamped SKB and drops timestamping for later packets if one is already pending.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-i2c.c`
- Purpose: provides the driver’s internal I2C master implementation, including enable/disable/abort control, FIFO-driven transfers, interrupt handling, and transfer serialization.
- Important symbols: `xgbe_i2c_xfer` is the core synchronous transfer path; `xgbe_i2c_isr_bh_work` processes FIFO/abort/STOP events; `xgbe_init_function_ptrs_i2c` exports the interface into `pdata->i2c_if`.
- Dependencies/config: depends on XI2C register accessors, `pdata->i2c_mutex`, `pdata->i2c_complete`, `pdata->i2c.op_state`, workqueues, and platform variant flag `irq_reissue_support`.
- Integration role: this is infrastructure for PHY-v2 SFP, GPIO expander, mux, external PHY, and redriver access. Higher layers use it indirectly through `pdata->i2c_if.i2c_xfer`.
- Risks: timeout is fixed at `HZ`; slow modules or bus contention may surface as `-ETIMEDOUT`. Interrupt masking/unmasking correctness is critical because the transfer engine starts implicitly from `TX_EMPTY`. Abort/error mapping is minimal and may collapse distinct hardware causes into `-EIO`.
- Study notes: transfers are single-buffer operations, not Linux `i2c_adapter` integration. Read commands are emitted into the TX FIFO and consumed later from RX FIFO, so `tx_len` and `rx_len` both track `op->len` for reads.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-main.c`
- Purpose: central driver scaffolding for allocation, default configuration, hardware/queue count setup, netdev registration, feature exposure, and module init/exit.
- Important symbols: `xgbe_alloc_pdata`, `xgbe_set_counts`, `xgbe_config_netdev`, `xgbe_deconfig_netdev`, and module entry points `xgbe_mod_init`/`xgbe_mod_exit`.
- Dependencies/config: wires together function-pointer tables from device/PHY/I2C/descriptor backends; uses `pdata->vdata` to select PHY implementation; exposes offload features based on `pdata->hw_feat`.
- Integration role: this file is the glue between bus-specific probe code (`xgbe-pci.c`, `xgbe-platform.c`) and all operational subsystems. After bus probe populates resources, `xgbe_config_netdev` finishes device initialization and registers the interface.
- Risks: initialization order matters: function pointers and hw features must exist before queue-count calculation and PHY init. Capability exposure is optimistic and assumes deeper code really supports every advertised feature on the current variant.
- Study notes: default queue counts scale with `num_online_cpus()` but are later constrained by hardware/IRQ counts; RSS is enabled by default via random key fill; PTP/debugfs registration is conditional and happens only after `register_netdev`.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-mdio.c`
- Purpose: implements the generic PHY/autonegotiation state machine independent of specific PHY hardware generation, including CL37/CL73 interrupt flow, mode switching, link status tracking, and fixed-link configuration.
- Important symbols: mode helpers (`xgbe_kr_mode`, `xgbe_kx_2500_mode`, etc.), AN control (`xgbe_an_restart`, `xgbe_an_disable_all`), CL37/CL73 state machines, `xgbe_phy_config_aneg`, `xgbe_phy_status`, and `xgbe_init_function_ptrs_phy`.
- Dependencies/config: depends on `pdata->phy_if.phy_impl` for hardware-specific behavior, MDIO accessors (`XMDIO_READ/WRITE`), AN IRQ/workqueues, and ethtool link settings stored in `pdata->phy.lks`.
- Integration role: serves as the common PHY control layer used by both PHY-v1 and PHY-v2 implementations. ethtool and open/restart flows call into this layer for validation, AN restart, and link resolution.
- Risks: logic is stateful across several fields (`an_state`, `an_result`, `kr_state`, `kx_state`, `parallel_detect`, `an_start`); incorrect reset/restart sequencing could strand the port. Link timeout logic intentionally waits around KR training, so pathologies there can delay recovery.
- Study notes: fixed-speed mode bypasses AN but still uses PHY implementation mode mapping; CL73 incompatible-link handling can flip between KR and KX modes and immediately restart negotiation.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pci.c`
- Purpose: PCI bus binding layer for v2/v3 devices, handling BAR mapping, device/port property discovery, IRQ vector allocation, netdev bring-up, suspend/resume, and variant selection.
- Important symbols: `xgbe_pci_probe`, `xgbe_config_multi_msi`, `xgbe_config_irqs`, `xgbe_pci_suspend`, `xgbe_pci_resume`, version tables `xgbe_v3`/`xgbe_v2a`/`xgbe_v2b`, and `xgbe_pci_table`.
- Dependencies/config: uses PCI managed resource APIs, AMD SMN access for some XPCS v3 cases, XP property registers for queue/fifo/port data, and `pdata->vdata` variant flags.
- Integration role: translates PCI resources and hardware properties into populated `xgbe_prv_data`, then hands off to shared core setup in `xgbe_config_netdev`.
- Risks: many behaviors depend on hardware property registers and host-bridge identity; wrong `xpcs_window_*` setup would break indirect PCS access. Suspend/resume must coordinate with interrupt quiescing and PHY low-power writes to avoid register access races.
- Study notes: interrupt model prefers multi-vector MSI/MSI-X and falls back to one shared interrupt; device variants tweak workaround flags at probe time based on root AMD device ID, not just NIC PCI ID.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-phy-v1.c`
- Purpose: PHY implementation for v1/platform-style backplane SerDes, centered on KR/KX mode programming via direct PCS/SerDes register writes and device properties.
- Important symbols: `struct xgbe_phy_data` stores per-speed SerDes tuning arrays; mode setters `xgbe_phy_kr_mode`, `xgbe_phy_kx_2500_mode`, `xgbe_phy_kx_1000_mode`; `xgbe_phy_init` loads device properties and supported modes; `xgbe_init_function_ptrs_phy_v1` exports the implementation.
- Dependencies/config: relies on firmware/device properties like `amd,speed-set`, `amd,serdes-*`, MDIO PCS registers, and SIR/RXTX register blocks. Only two speed-set combinations are accepted: `1000/10000` and `2500/10000`.
- Integration role: plugged into the generic MDIO layer via `pdata->vdata->init_function_ptrs_phy_impl`, providing hardware-specific mode switches, AN outcome interpretation, and KR training hooks.
- Risks: property parsing is strict; malformed or missing platform properties fail initialization. Mode support is intentionally narrow, so bad speed/mode combinations return `XGBE_MODE_UNKNOWN` and propagate as link config failure.
- Study notes: switching modes performs PCS power cycles plus SerDes rate-change sequences; link status is simple PCS latch-low polling with no external PHY/SFP complexity.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-phy-v2.c`
- Purpose: PHY implementation for newer devices with multiple port modes, SFP/I2C/MDIO integration, external PHY support, mailbox-driven rate changes, redriver handling, CDR workarounds, and RX adaptation.
- Important symbols: large `struct xgbe_phy_data`; SFP parsing and EEPROM helpers; MDIO/I2C mux ownership (`xgbe_phy_get_comm_ownership`); mode setters (`xgbe_phy_sfi_mode`, `xgbe_phy_kr_mode`, etc.); AN outcome helpers; RX adaptation/data-path stop-start helpers.
- Dependencies/config: depends on internal I2C interface, hardware mutex registers, external MDIO accessors, PHYLIB (`struct phy_device`, `mdiobus_register`, `phy_start_aneg`), XP property registers, mailbox command registers, and optional redriver models/interfaces.
- Integration role: this is the most feature-rich PHY backend. It bridges the MAC driver to pluggable optics, external copper PHYs, KR/SFI/KX/SGMII mode control, and firmware mailbox sequencing on v2/v3 hardware.
- Risks: highly stateful and cross-coupled. SFP presence changes can force AN restart; external PHY quirks rewrite device registers; RX adaptation temporarily stops the data path to avoid CRC corruption; mailbox timeout recovery uses RX reset heuristics. Errors here can look like intermittent link flaps rather than clean failures.
- Study notes: port capabilities are derived from XP property registers, not a static table. Autonegotiation mode selection depends on port mode and redriver presence. SFP EEPROM checksum validation gates module acceptance. External PHY access is serialized through both software and hardware mutexes because I2C/MDIO/GPIO lines are shared.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-platform.c`
- Purpose: platform/SoC bus binding layer for v1 devices, handling DT/ACPI resource discovery, clock acquisition, IRQ assignment, PHY companion device lookup, and suspend/resume.
- Important symbols: `xgbe_platform_probe`, `xgbe_get_phy_pdev`, `xgbe_of_get_phy_pdev`, `xgbe_acpi_support`, `xgbe_of_support`, static variant data `xgbe_v1`, and platform driver registration helpers.
- Dependencies/config: uses platform resources for XGMAC/XPCS/RXTX/SIR blocks, DT or ACPI properties for clocks and MAC/PHY configuration, and `phy-handle`/grouped-resource conventions.
- Integration role: bus-specific front-end for the older platform variant; after resource discovery it delegates to shared core logic via `xgbe_set_counts` and `xgbe_config_netdev`.
- Risks: probe logic depends on exact resource ordering, especially when PHY and MAC resources are grouped in one platform device. `xgbe_platform_probe` always assumes XGMAC and AN IRQs exist, and per-channel IRQ support is optional but property-driven.
- Study notes: unlike PCI, this path selects `xgbe_v1` only; PHY mode property must be `"xgmii"`; DMA coherency handling is derived from `device_get_dma_attr`, which influences AXI/cache behavior fields in `pdata`.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-pps.c`
- Purpose: configures hardware PPS/per-out channels on the MAC timestamp block.
- Important symbols: `xgbe_pps_config`, plus small helpers `get_pps_mask`, `get_pps_cmd`, and `get_target_mode_sel`.
- Dependencies/config: uses `MAC_PPSCR` and per-channel target-time/interval/width registers; period conversion divides nanoseconds by `XGBE_V2_TSTAMP_SSINC`.
- Integration role: low-level helper used by the PTP clock `enable` callback in `xgbe-ptp.c` when userspace requests `PTP_CLK_REQ_PEROUT`.
- Risks: refuses configuration if target-time register is busy or computed period is too small (`< 4`). Period conversion is tied to a constant rather than variant-specific runtime state in this file, so correctness depends on that constant matching the active timestamp increment model.
- Study notes: pulse width is hard-coded to 50% duty cycle; disabling a PPS output is done via command field update plus `PPSEN0`.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-ptp.c`
- Purpose: registers and implements the Linux PTP clock interface on top of the hardware timestamp block.
- Important symbols: PTP callbacks `xgbe_adjfine`, `xgbe_adjtime`, `xgbe_gettimex`, `xgbe_settime`, `xgbe_enable`, plus `xgbe_ptp_register` and `xgbe_ptp_unregister`.
- Dependencies/config: depends on timestamp register helpers from `xgbe-hwtstamp.c`, `pdata->tstamp_lock`, PPS support (`pdata->pps`), and hardware feature counts (`pps_out_num`, `aux_snap_num`).
- Integration role: exposes the NIC’s hardware clock to the kernel/userland PTP stack, while delegating raw register operations to the timestamp helper layer.
- Risks: `max_adj` is set to `pdata->ptpclk_rate`; whether that is the ideal bound depends on hardware semantics not shown here. `xgbe_enable` assumes `request->perout.index` is valid for `pdata->pps`.
- Study notes: registration zeroes `MAC_TSCR` and defaults hwtstamp config to off/none; `gettimex64` brackets hardware reads with system timestamps for cross-timestamping support.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-selftest.c`
- Purpose: implements ethtool offline self-tests using loopback packet injection and validation.
- Important symbols: `struct xgbe_test`, `xgbe_selftests[]`, `__xgbe_test_loopback`, `xgbe_test_mac_loopback`, `xgbe_test_phy_loopback`, `xgbe_test_sph`, `xgbe_test_jumbo`, and string/count helpers.
- Dependencies/config: uses `net/selftests.h` packet helpers (`net_test_get_skb`, `struct net_test_priv`, `NET_TEST_PKT_MAGIC`), driver loopback controls (`xgbe_enable_mac_loopback`, `phy_loopback`), and ext stats (`rx_split_header_packets`).
- Integration role: hooked into ethtool via `.self_test`, `.get_strings`, and `.get_sset_count`; gives userspace a way to verify MAC loopback, PHY loopback, split-header handling, and jumbo receive path.
- Risks: only supports offline tests and requires carrier up; failures in loopback enabling abort the sequence early. PHY loopback depends on `dev->phydev`, so support varies by configuration.
- Study notes: validation inspects full Ethernet/IP/TCP/UDP framing plus a selftest payload header; split-header verification is indirect, using packet success plus a counter increment check.

## `sources/bpf-next/drivers/net/ethernet/amd/xgbe/xgbe-smn.h`
- Purpose: thin compatibility header for AMD SMN register access used by some PCI/XPCS paths.
- Important symbols: conditional declarations of `amd_smn_write` and `amd_smn_read`; fallback stubs return `-ENODEV` when `CONFIG_AMD_NB` is not enabled.
- Dependencies/config: gated entirely by `CONFIG_AMD_NB`; includes `<asm/amd/nb.h>` when available.
- Integration role: lets the PCI driver compile against optional SMN support while degrading gracefully on builds without AMD northbridge support.
- Risks: callers must handle `-ENODEV`; otherwise XPCS-v3 access on unsupported builds would fail at runtime.
- Study notes: there is no local logic beyond compile-time fallback, so behavior is defined by the external AMD NB implementation when enabled.
