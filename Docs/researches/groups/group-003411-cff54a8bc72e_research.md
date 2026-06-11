## `sources/bpf-next/drivers/usb/dwc3/dwc3-imx8mp.c`
- Purpose: NXP i.MX8MP/i.MX95 platform glue that configures wrapper registers, injects DWC3/XHCI quirks via a software node, populates the `snps,dwc3` child, and mediates system/runtime PM wake behavior.
- Key symbols/config: `struct dwc3_imx8mp`; glue regs `USB_CTRL0/1`; wake regs `USB_WAKEUP_CTRL` and bitfields; DT booleans `fsl,permanently-attached`, `fsl,disable-port-power-control`, `fsl,over-current-active-low`, `fsl,power-active-low`; `dwc3_imx_pre_set_role()` disables DWC3 autosuspend in host mode.
- Dependencies/integration: pulls the child `snps,dwc3` platform device, writes `dwc3->glue_ops`, resumes either `dwc->xhci->dev` or `dwc->dev` from threaded IRQ, and relies on runtime PM plus `device_add_software_node()` for xHCI quirks.
- Risks/study notes: behavior differs when glue MMIO resource 1 is absent; IRQ path dereferences child `dwc3` state during suspend/resume; resume replays glue register config after power loss and uses a fixed 9-10 ms host delay, which is timing-sensitive board integration logic.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-keystone.c`
- Purpose: TI Keystone/AM65 wrapper that powers and initializes an optional USB3 PHY, optionally manages a wrapper IRQ block, and populates the DWC3 child.
- Key symbols/config: `struct dwc3_keystone`; USBSS register helpers `kdwc3_readl/writel`; wrapper IRQ bits `USBSS_IRQ_*`; `ti,am654-dwc3` skips wrapper IRQ programming entirely.
- Dependencies/integration: depends on generic PHY APIs (`phy_pm_runtime_get_sync`, `phy_reset/init/power_on`), runtime PM on the wrapper device, and `of_platform_populate()` for child registration.
- Risks/study notes: probe error paths unwind PM/PHY state manually; `kdwc3_disable_irqs()` reads from `IRQENABLE_SET_0` rather than CLR register semantics, so wrapper register behavior matters; AM65 special-casing suggests SoC-specific interrupt topology assumptions.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-meson-g12a.c`
- Purpose: Amlogic multi-SoC glue for USB2/USB3 PHY control, glue register programming, OTG ID-based role switching, regulator handling, and PM for GXL/GXM/AXG/G12A/A1 families.
- Key symbols/config: `struct dwc3_meson_g12a` and per-SoC `drvdata`; regmaps for `USB_R*` and per-port `U2P_R*`; clock tables and PHY name tables; OTG path uses `usb_role_switch`, `USB_R5_ID_DIG_*`, and optional `vbus` regulator.
- Dependencies/integration: uses `regmap`, `reset_control`, `phy_init/power_on`, `usb_get_dr_mode`, `of_platform_populate`, and discovers both `snps,dwc3` and `snps,dwc2` children to wire a role switch.
- Risks/study notes: several SoC quirks are encoded in data tables, including known broken manual OTG on GXL/GXM; GXL/GXM `num_clks = ARRAY_SIZE(meson_g12a_clocks)` looks intentional but non-obvious; suspend/resume redoes reset and PHY bring-up, so failures can leave partially reinitialized hardware.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-octeon.c`
- Purpose: Cavium Octeon III host-oriented glue that directly sequences UCTL/UAHC/PHY reset, clock, spread-spectrum, endian, and optional GPIO power-control registers before instantiating the DWC3 child.
- Key symbols/config: large UCTL register map (`USBDRD_UCTL_CTL`, `HOST_CFG`, `SHIM_CFG`); `dwc3_octeon_setup()` implements the documented init sequence; DT properties `refclk-frequency`, `refclk-type-ss`, `refclk-type-hs`, and optional `power` array drive clock and GPIO selection.
- Dependencies/integration: architecture-specific CSR access under `CONFIG_CAVIUM_OCTEON_SOC`; generic `of_platform_populate()` only after wrapper setup, endian setup, and PHY reset deassertion.
- Risks/study notes: this code assumes host mode (`DRD_MODE` cleared unconditionally); fallback stubs outside Octeon SOC support mostly return dummy values, so non-Octeon builds compile but are not functional; the clock-divider and reference-clock mapping logic is highly board/SoC specific and worth cross-checking against datasheets.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-of-simple.c`
- Purpose: minimal OF glue for simple integrations that only need reset deassertion, bulk clock enable, child population, and basic PM.
- Key symbols/config: `struct dwc3_of_simple`; `need_reset` is set only for `rockchip,rk3399-dwc3` to toggle resets across suspend/resume; matched compatibles are Rockchip, Spreadtrum, Allwinner, HiSilicon, Intel Keem Bay.
- Dependencies/integration: uses `of_reset_control_array_get_optional_exclusive`, `clk_bulk_get_all`, `of_platform_populate`, and runtime PM, with a shared teardown helper used by remove and shutdown.
- Risks/study notes: no role/PHY/wrapper register handling exists here, so this file only fits “clock/reset wrapper” integrations; teardown asserts resets and releases clocks aggressively, which is simple but assumes no extra child-specific shutdown sequencing is required.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-omap.c`
- Purpose: TI OMAP/AM437x wrapper driver that manages wrapper IRQs, UTMI OTG mailbox state, extcon-driven ID/VBUS transitions, and child DWC3 population.
- Key symbols/config: `struct dwc3_omap`; wrapper offset indirection via `dwc3_omap_map_offset()` for AM437x; mailbox programming in `dwc3_omap_set_mailbox()` drives `IDDIG`, `VBUSVALID`, `SESSVALID`, `SESSEND`, plus optional `vbus` regulator.
- Dependencies/integration: depends on extcon notifiers for `EXTCON_USB` and `EXTCON_USB_HOST`, threaded IRQ handling for wrapper status bits, runtime PM, and `of_platform_populate()` to create the core.
- Risks/study notes: `complete()` PM callback unconditionally calls `extcon_get_state(omap->edev, ...)`, so extcon absence would need the surrounding lifecycle assumptions to hold; many wrapper offsets are manually derived by subtraction/addition, so studying register layout compatibility is important.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-pci.c`
- Purpose: PCI glue that creates a synthetic `dwc3` platform device from PCI BAR0/IRQ, adds per-vendor software-node quirks, and handles Intel/AMD platform oddities and PM hooks.
- Key symbols/config: `struct dwc3_pci`; many PCI IDs; software-node property sets for Intel BYT/MRFLD/common and AMD; BYT-specific ULPI refclock enable, GPIO lookup tables, and optional charger-detect mode; Intel BXT/EHL-family `_DSM` PM control via GUID.
- Dependencies/integration: uses PCI core, ACPI companion propagation, GPIO lookup/ACPI GPIO mappings, DMI/ACPI heuristics, runtime/system PM `_DSM` calls, and asynchronous `wakeup_work` to resume the child after PCI runtime resume.
- Risks/study notes: this file is a policy-heavy quirk concentrator; BYT paths modify global GPIO lookup state and rely on firmware heuristics; child DWC3 properties are injected entirely through software nodes, so debugging often requires checking the effective synthesized property set rather than DT/ACPI tables.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-qcom-legacy.c`
- Purpose: legacy Qualcomm wrapper that still instantiates DWC3 as an OF child and manages QSCRATCH, extcon-based VBUS override, wake IRQs, clocks, resets, and interconnect voting around it.
- Key symbols/config: `struct dwc3_qcom`; QSCRATCH regs for VBUS override and UTMI/PIPE selection; per-port wake IRQ slots; interconnect bandwidth presets; property `qcom,select-utmi-as-pipe-clk`; optional `wakeup-source`.
- Dependencies/integration: uses extcon for legacy role approximation, direct child lookup via `of_get_compatible_child(...,"snps,dwc3")`, interconnect APIs, named wake IRQs, and a layering violation through `platform_get_drvdata(qcom->dwc3)` to inspect `struct dwc3`.
- Risks/study notes: this is transitional code and explicitly violates layering to inspect host/xHCI state; suspend wake logic depends on USB2 line-state IRQ polarity chosen from current port speed; compare with `dwc3-qcom.c` to understand what moved into generic core/glue APIs.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-qcom.c`
- Purpose: newer Qualcomm glue that embeds `struct dwc3`, calls `dwc3_core_probe()` directly, and connects Qualcomm wrapper-specific role/VBUS/wake/ICC logic through `glue_ops` and generic PM helpers.
- Key symbols/config: `struct dwc3_qcom` with embedded `struct dwc3 dwc`; `dwc3_qcom_glue_ops` implements `pre_set_role` and `pre_run_stop`; uses `DWC3_DEFAULT_PROPERTIES`, `dwc3_pm_suspend/resume`, `dwc3_runtime_suspend/resume/idle`.
- Dependencies/integration: depends on `core.h`/`glue.h` internal APIs rather than OF child population; still manages QSCRATCH, clocks, resets, named wake IRQs, and interconnect paths, but role notifications now flow from DWC3 core callbacks instead of extcon.
- Risks/study notes: probe manually slices the main MEM resource to map the QSCRATCH subregion (`SDM845_QSCRATCH_BASE_OFFSET/SIZE`), so SoC layout assumptions are baked in; `dwc3_qcom_set_role_notifier()` toggles VBUS override based on previous/current role and runtime PM availability, making role-switch ordering worth studying closely.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-rtk.c`
- Purpose: Realtek wrapper that applies SoC-specific register workarounds, optionally registers a userspace-visible role switch, initializes the DWC3 child, and mirrors role changes into both DWC3 and USB2 PHY mux state.
- Key symbols/config: `struct dwc3_rtk`; wrapper regs like `WRAP_CTR_REG`, `WRAP_USB2_PHY_REG`, `WRAP_USB_HMAC_CTR0_REG`; SoC detection via `soc_device_match()` for Kylin/Hercules/Thor; `__get_dwc3_maximum_speed()` inspects child DT `maximum-speed`.
- Dependencies/integration: uses `of_platform_populate`, child lookup for `snps,dwc3`, optional `usb-role-switch` property on the child, and wrapper-side USB2 mux switching before/after `usb_role_switch_set_role()`.
- Risks/study notes: hardware sequencing is board/SoC workaround heavy and encoded as register pokes plus delays (`mdelay(10)`); wrapper-owned role switch may shadow the core’s own role switch, so interaction between `rtk->role_switch` and `rtk->dwc->role_sw` deserves careful trace review.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-st.c`
- Purpose: STMicroelectronics glue that programs syscfg/static DRD mode, resets glue logic, configures VBUS signal muxing, and instantiates a DWC3 child.
- Key symbols/config: `struct st_dwc3`; glue regs `CLKRST_CTRL`, `USB2_VBUS_MNGMNT_SEL1`; syscfg bitfield mask `USB3_CONTROL_MASK` with static host/device selection bits; `st,syscfg` phandle plus `syscfg-reg` resource provide the external control register.
- Dependencies/integration: uses syscon `regmap`, named resets `powerdown` and `softreset`, `usb_get_dr_mode()` from the child device, and `of_platform_populate()` for the core.
- Risks/study notes: comments say OTG/dual-role are unsupported here even though the DWC3 IP is DRD-capable; `USB3_CONTROL_MASK` is used as a preserve/clear mask rather than a plain bitmask, so reading the register programming intent carefully matters.

## `sources/bpf-next/drivers/usb/dwc3/dwc3-xilinx.c`
- Purpose: Xilinx ZynqMP/Versal glue that handles reset sequencing, optional USB3 PHY, DMA coherency routing, software-node injection, child population, and PM.
- Key symbols/config: `struct dwc3_xlnx`; platform init function pointer selected from OF match; ZynqMP path controls `usb_crst`/`usb_hibrst`/`usb_apbrst`, PIPE clock select, power-present, optional ULPI reset GPIO; `dwc3_set_swnode()` injects `snps,gsbuscfg0-reqinfo=0xffff` for coherent DMA children.
- Dependencies/integration: depends on bulk clocks, optional PHY, reset controls, `of_dma_is_coherent()`/`device_iommu_mapped()`, managed software nodes, and `of_platform_populate()` for the DWC3 child.
- Risks/study notes: ZynqMP reset behavior intentionally differs when `usb3-phy` is absent to avoid breaking existing configurations; PM suspend/resume only explicitly tears down/restarts the PHY and clocks, so wrapper register persistence assumptions should be validated on each platform.

## `sources/bpf-next/drivers/usb/dwc3/ep0.c`
- Purpose: core EP0 state machine for DWC3 gadget mode, covering SETUP parsing, standard request handling, TRB preparation, DATA/STATUS phase transitions, delayed status, stalls, and completion/error paths.
- Key symbols/config: central states/events are `EP0_SETUP_PHASE`, `EP0_DATA_PHASE`, `EP0_STATUS_PHASE`, `dwc->ep0_next_event`, `dwc->three_stage_setup`, `dwc->ep0_expect_in`; TRB helpers `dwc3_ep0_prepare_one_trb()` / `dwc3_ep0_start_trans()`; request path `__dwc3_gadget_ep0_queue()` and delegate hook `dwc3_ep0_delegate_req()`.
- Dependencies/integration: interacts heavily with gadget core structures (`usb_request`, `usb_ctrlrequest`, `usb_gadget_set_state`), DWC3 command helpers (`dwc3_send_gadget_ep_cmd`, `dwc3_send_gadget_generic_command`), endpoint halt/transfer-stop helpers, and the gadget driver’s `setup()` callback.
- Risks/study notes: control-transfer handling is full of hardware-specific workarounds, especially immediate DATA-phase start, bounce TRBs for unaligned OUT and zero-length cases, and `SETUP_PENDING` completion semantics; several paths intentionally unlock and call gadget driver callbacks (`async_callbacks`), so concurrency and state transitions around delayed status, back-to-back SETUPs, and ENDTRANSFER completion are the main study hotspots.
