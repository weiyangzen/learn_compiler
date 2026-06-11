## `sources/bpf-next/drivers/phy/tegra/xusb-tegra124.c`
Purpose: Tegra124-specific XUSB pad controller implementation. It defines SoC register layouts, fuse calibration decoding, per-pad/per-lane descriptors, PHY ops for USB2/ULPI/HSIC/PCIe/SATA, USB3 context save, and the exported `tegra124_xusb_padctl_soc` descriptor consumed by the generic core.

Important symbols/configuration:
- Large register/mask block for PADCTL, ELPG, PLL, USB2/HSIC/USB3 tuning.
- `struct tegra124_xusb_fuse_calibration` and `tegra124_xusb_padctl` store fuse-derived USB2 analog parameters.
- `tegra124_xusb_padctl_enable()/disable()` reference-count AUX mux power/clamp sequencing.
- Pad/PHY families are split cleanly: `usb2`, `ulpi`, `hsic`, `pcie`, `sata`, each with lane probe/remove ops and `phy_ops`.
- `tegra124_usb3_save_context()` captures tuned DFE/CTLE values from live hardware back into `struct tegra_xusb_usb3_port`.

Dependencies/integration:
- Relies heavily on generic helpers/types from `xusb.h`/`xusb.c`: `tegra_xusb_pad_init`, `tegra_xusb_pad_register`, `tegra_xusb_find_*_port`, lane parsing, and port release/remove helpers.
- Uses Tegra fuse API (`tegra_fuse_readl`), regulators, clocks/resets via generic kernel subsystems, and Linux generic PHY.
- Integration point is `tegra124_xusb_padctl_soc`, which declares pads, port counts, supply names, and padctl ops.

Risks:
- `tegra124_sata_phy_power_off()` appears suspicious: it uses `value |= ~XUSB_PADCTL_IOPHY_MISC_PAD_S0_CTL1_IDDQ_OVRD` and `value |= ~...IDDQ`, which sets nearly all bits rather than setting the intended bits.
- USB2 `hs_curr_level[index] + hs_curr_level_offset` is written without bounds clamping, unlike newer SoCs.
- Several port `enable/disable` hooks are stubs; real work is concentrated in PHY power ops, so sequencing assumptions live outside the port layer.
- USB3 enable path includes a TODO admitting PCIe/SATA PHY sequencing may not be ideally placed.

Study notes:
- Good baseline for older Tegra design: per-SoC code is register-centric and direct.
- Compare with Tegra210/186 to see evolution toward suspend context save, sleepwalk, and more structured UTMI handling.

## `sources/bpf-next/drivers/phy/tegra/xusb-tegra186.c`
Purpose: Tegra186-family XUSB padctl driver, also reused for Tegra194/Tegra234 with SoC descriptors. It adds AO-register handling, UTMI/USB3 sleepwalk and wake support, OTG role override logic, suspend context save/restore, and per-SoC feature flags.

Important symbols/configuration:
- `struct tegra186_xusb_padctl` adds `ao_regs`, fuse calibration, UTMI tracking clock, enabled bitmap, and saved padctl context.
- UTMI sleepwalk/wake logic is implemented in `tegra186_utmi_enable/disable_phy_sleepwalk()` and `*_wake()` using AO registers.
- UTMI pad bias/tracking is centralized in `tegra186_utmi_bias_pad_power_on/off()` and `tegra186_utmi_pad_power_on/down()`.
- OTG role transitions are handled by `tegra186_xusb_padctl_vbus_override()`, `tegra186_xusb_padctl_id_override()`, and `tegra186_utmi_phy_set_mode()`.
- SoC feature flags in `tegra_xusb_padctl_soc` materially change behavior: `supports_gen2`, `poll_trk_completed`, `trk_hw_mode`, `trk_update_on_idle`, `supports_lp_cfg_en`.

Dependencies/integration:
- Depends on `xusb.h` core objects plus Tegra fuse API and an extra `"ao"` MMIO resource.
- USB2 pad probe acquires a `"trk"` clock used for UTMI bias tracking.
- `tegra186_xusb_padctl_ops` exposes suspend/resume save-restore and UTMI helpers back to the generic core.
- Same implementation body services Tegra186, Tegra194, and Tegra234 via different lane counts, supply sets, and feature flags.

Risks:
- `tegra186_usb3_pad_remove()` casts `pad` with `to_usb2_pad()` instead of `to_usb3_pad()`. `kfree()` still frees the same allocation base, but the type is clearly wrong and fragile.
- Several `phy_init/exit` and port `enable/disable` hooks are empty; important behavior is elsewhere, which increases coupling to the generic core and controller consumers.
- Role override code toggles regulator state only in certain transitions; correct behavior depends on callers using `PHY_MODE_USB_OTG` submodes consistently.

Study notes:
- This file shows the shift from older PADCTL-only logic to split PADCTL/AO domains.
- Tegra194/234 support is mostly data-driven reuse of Tegra186 logic, so the `tegra_xusb_padctl_soc` flags are key to understanding behavior differences.

## `sources/bpf-next/drivers/phy/tegra/xusb-tegra210.c`
Purpose: Tegra210-specific XUSB padctl implementation. It sits between Tegra124 and Tegra186 in complexity: adds PMC sleepwalk integration, richer UPHY PLL bring-up for PCIe/SATA/USB3 multiplexing, fake USB3 companion handling for OTG/peripheral USB2, and suspend/resume context save.

Important symbols/configuration:
- `struct tegra210_xusb_padctl` stores fuse calibration, PMC `regmap`, and saved context.
- `tegra210_usb3_map[]` and `tegra210_usb3_lane_map()` translate between UPHY lanes and logical USB3 ports; this mapping drives wake/sleepwalk and USB3 power sequencing.
- `tegra210_pex_uphy_enable()/disable()` and `tegra210_sata_uphy_enable()/disable()` perform explicit PLL calibration/lock/RCAL sequences plus IDDQ handling.
- USB2 uses fuse tuning plus optional `usb3_port_fake` support to emulate a companion USB3 port for OTG/peripheral cases without a real companion.
- PMC-backed sleepwalk is implemented for both UTMI and HSIC using `regmap` registers obtained from the `nvidia,pmc` phandle.

Dependencies/integration:
- Uses `xusb.c` generic pad/port framework plus Tegra-specific helpers declared elsewhere: `tegra210_plle_hw_sequence_*()`, `tegra210_sata_pll_hw_*()`, `tegra_sku_info.revision`.
- Depends on an optional PMC regmap named `"usb_sleepwalk"`; without it, sleepwalk helpers return `-EOPNOTSUPP`.
- Exports `tegra210_xusb_padctl_soc` with `need_fake_usb3_port = true`, which the generic core uses to assign unused USB3 ports to certain USB2 ports.

Risks:
- `tegra210_hsic_phy_power_off()` reads `XUSB_PADCTL_HSIC_PADX_CTL0(index)` but writes the modified value to `XUSB_PADCTL_HSIC_PADX_CTL1(index)`; that looks like a real register-target bug.
- UPHY bring-up code is timing-sensitive and duplicated across PCIe and SATA flows; failures unwind partially, so sequencing bugs are hard to isolate.
- Fake USB3 port logic is subtle: USB2 power-on/off manipulates SS port mapping and ELPG state even for non-real SS companions.
- USB2 current level offset is not clamped before programming, unlike Tegra186.

Study notes:
- Best file here for studying Tegra XUSB power sequencing end-to-end: fuse calibration, PMC sleepwalk, UPHY PLL init, and suspend/resume context handling are all present.
- The PMC sleepwalk functions closely parallel Tegra186 AO sleepwalk logic, but through regmap and different register layout.

## `sources/bpf-next/drivers/phy/tegra/xusb.c`
Purpose: Generic Tegra XUSB pad controller core. It matches the DT compatible to a SoC descriptor, maps registers/reset/regulators, constructs pads/lanes/ports from DT, programs lane mux selections, handles USB role switch plumbing, and exposes cross-driver helper APIs.

Important symbols/configuration:
- `tegra_xusb_padctl_of_match[]` binds compatibles to SoC descriptors exported by the per-SoC files.
- Pad lifecycle: `tegra_xusb_pad_init()`, `tegra_xusb_pad_register()`, `tegra_xusb_pad_unregister()`, `tegra_xusb_setup_pads()`.
- Port lifecycle: `tegra_xusb_port_init()`, `tegra_xusb_add_*_port()`, `tegra_xusb_setup_ports()`, `tegra_xusb_port_unregister()`.
- Lane programming is centralized in `tegra_xusb_lane_program()`: optional IDDQ enable, mux write, optional IDDQ disable.
- OTG/peripheral support is implemented with `usb_role_switch`, a synthetic `usb_phy`, and `usb_phy_work` notifications.
- Exported helpers wrap SoC/lane ops: sleepwalk, wake, USB3 context save, LFPS detect, VBUS override, UTMI pad power, companion lookup, etc.

Dependencies/integration:
- Consumes the descriptor model from `xusb.h` and per-SoC files.
- Depends on standard kernel device tree, generic PHY, USB role switch, regulator bulk, reset control, and workqueue APIs.
- Backward compatibility path exists via `tegra_xusb_padctl_legacy_probe()` if the DT lacks the `pads` child.

Risks:
- `tegra_xusb_add_hsic_port()` returns early on lane-map failure without unregistering the already added device, unlike USB2/ULPI/USB3 add paths; that looks like a leak/incomplete cleanup path.
- Role-switch setup fabricates `port->dev.driver` ownership state to satisfy USB role switch expectations; comment explicitly calls this suboptimal.
- Many behaviors depend on DT structure and naming conventions (`pads`, `ports`, `lanes`, `nvidia,function`, `nvidia,usb2-companion`, `mode`, `usb-role-switch`), so misdescribed DTs fail late.

Study notes:
- This is the architectural hub. Read it first for object model and lifecycle, then per-SoC files for hardware policy.
- Key pattern: generic core owns discovery and object wiring; SoC files contribute register semantics and per-family power sequences.

## `sources/bpf-next/drivers/phy/tegra/xusb.h`
Purpose: Shared internal interface for Tegra XUSB padctl drivers. It defines the descriptor model, runtime objects, helper inlines, SoC ops tables, and exported per-SoC `tegra_xusb_padctl_soc` declarations.

Important symbols/configuration:
- Descriptor layer: `tegra_xusb_lane_soc`, `tegra_xusb_pad_soc`, `tegra_xusb_padctl_soc`.
- Runtime layer: `tegra_xusb_lane`, `tegra_xusb_pad`, `tegra_xusb_port`, `tegra_xusb_padctl`, plus typed wrappers for USB2/USB3/HSIC/ULPI/PCIe/SATA lanes/pads/ports.
- Extensibility hooks:
  - `struct tegra_xusb_lane_ops` for per-lane probe/remove, IDDQ, sleepwalk, wake, remote-wake detection.
  - `struct tegra_xusb_padctl_ops` for SoC probe/remove, suspend/resume, VBUS override, LFPS, USB3 context save, UTMI helpers.
  - `struct tegra_xusb_port_ops` for port lifecycle and lane mapping.
- Access helpers `padctl_readl()`, `padctl_writel()`, and `padctl_readl_poll()` wrap MMIO with debug logging.

Dependencies/integration:
- Used by all Tegra XUSB source files in this subset.
- Pulls in generic kernel types for mutexes, workqueues, USB role/OTG, polling, regulators, and clocks.
- Public helper declarations at bottom match the implementations exported from `xusb.c`.

Risks:
- `struct tegra_xusb_lane_map` contains a `func` member, but current generic mapping helper only uses `port`, `type`, and external `function`; this may reflect unused/leftover design.
- Several typed `to_*()` helpers assume the correct container type; mismatched use, as seen in `xusb-tegra186.c`, compiles cleanly and is easy to miss.
- `padctl_readl_poll()` returns `u32` but semantically carries an error code from `readl_poll_timeout()`.

Study notes:
- This header defines the driver’s real abstraction boundary.
- The `*_soc` structs are the main “configuration language” for new SoC support.

## `sources/bpf-next/drivers/phy/ti/Kconfig`
Purpose: Kconfig menu entries for TI PHY drivers in `drivers/phy/ti`.

Important symbols/configuration:
- Defines build options such as `PHY_DA8XX_USB`, `PHY_DM816X_USB`, `PHY_AM654_SERDES`, `PHY_J721E_WIZ`, `OMAP_CONTROL_PHY`, `OMAP_USB2`, `TI_PIPE3`, `PHY_TUSB1210`, `TWL4030_USB`, and hidden `PHY_TI_GMII_SEL`.
- Each option encodes platform dependencies (`ARCH_*`, `OF`, `COMMON_CLK`, `USB_SUPPORT`, etc.) and selected subsystems (`GENERIC_PHY`, `USB_PHY`, `REGMAP_MMIO`, `MUX_MMIO`, `MULTIPLEXER`).

Dependencies/integration:
- Directly controls which TI PHY objects in the sibling `Makefile` are built.
- Help text documents rough hardware scope: USB PHYs, SERDES, wrapper/WIZ, Ethernet GMII selector.

Risks:
- `PHY_TI_GMII_SEL` is tristate without a prompt, so it is intended to be selected indirectly; enabling expectations depend on other Kconfig logic outside this snippet.
- Some entries use `COMPILE_TEST`, so build coverage can exceed runtime-supported platforms.

Study notes:
- This file is build metadata only; it does not expose runtime ABI, but it is the authoritative source for symbol names and subsystem selections.

## `sources/bpf-next/drivers/phy/ti/Makefile`
Purpose: Kbuild object list for TI PHY drivers.

Important symbols/configuration:
- Straight `obj-$(CONFIG_...) += file.o` mapping for each TI PHY Kconfig symbol.
- Notable mappings: `CONFIG_PHY_AM654_SERDES -> phy-am654-serdes.o`, `CONFIG_PHY_J721E_WIZ -> phy-j721e-wiz.o`, `CONFIG_PHY_TI_GMII_SEL -> phy-gmii-sel.o`.

Dependencies/integration:
- Consumes the Kconfig symbols from the adjacent `Kconfig`.
- Controls which object files are linked into the kernel or built as modules.

Risks:
- No logic here beyond symbol-to-object mapping; correctness depends entirely on matching symbol names with Kconfig entries and source filenames.

Study notes:
- Useful as a quick cross-check for naming consistency and for identifying which source files correspond to each TI PHY feature flag.
