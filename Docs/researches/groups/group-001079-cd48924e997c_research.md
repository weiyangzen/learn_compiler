## `sources/bpf-next/drivers/bus/mvebu-mbus.c`
- Purpose: Marvell EBU MBUS address-window driver for Kirkwood/Armada/Dove/Orion/MV78xx0. It discovers SDRAM decode windows, exposes them through `mv_mbus_dram_info*()`, manages CPU-to-device windows through exported add/delete APIs, preserves state across suspend/resume, and exposes debugfs state.
- Important symbols: `struct mvebu_mbus_state`, `struct mvebu_mbus_soc_data`, `mvebu_mbus_read_window()`, `mvebu_mbus_setup_window()`, `mvebu_mbus_common_init()`, `mvebu_mbus_dt_init()`, `mvebu_mbus_add_window*_by_id()`, `mvebu_mbus_get_{dram,io}_win_info()`. SoC variation is table-driven via `of_mvebu_mbus_ids[]` plus per-SoC window-offset/remap callbacks.
- Dependencies/integration: MMIO-heavy driver using DT (`of_address_to_resource`, `of_range_parser`), memblock for the MBUS bridge hole, syscore suspend/resume, and debugfs. Child drivers depend on the exported DRAM target metadata and PCIe aperture helpers.
- Risks/study notes: window overlap checks ignore `target`/`attr` and only reject physical-range overlap; `mvebu_mbus_get_io_win_info()` appears off-by-one (`<= wbase + *size` rather than `size - 1`); setup only writes low base/remap fields, so practical addressing is constrained to visible low bits; debug output mixes inclusive/exclusive end conventions.

## `sources/bpf-next/drivers/bus/omap-ocp2scp.c`
- Purpose: tiny bridge driver that populates child devices behind an OMAP OCP-to-SCP bus and, on most compatibles, patches the `OCP2SCP_TIMING` register so read-path timing is sane.
- Important symbols: `omap_ocp2scp_probe()`, `omap_ocp2scp_remove()`, `OCP2SCP_TIMING`, `SYNC2_MASK`, and the OF match table for `"ti,omap-ocp2scp"` / `"ti,am437x-ocp2scp"`.
- Dependencies/integration: uses DT child population, runtime PM, and one MMIO resource. `"ti,am437x-ocp2scp"` is special-cased to skip the timing rewrite.
- Risks/study notes: `pm_runtime_get_sync()` return is ignored; error paths depopulate children but do not attempt finer-grained rollback of any partial child probe side effects; functionality is otherwise intentionally narrow.

## `sources/bpf-next/drivers/bus/omap_l3_noc.c`
- Purpose: OMAP4/5/DRA7/AM4372 L3 NoC error interrupt handler. It decodes target/master information from L3 error logs, prints diagnostics, clears or masks offending sources, and restores mask state after resume.
- Important symbols: `l3_handle_target()`, `l3_interrupt_handler()`, `omap_l3_probe()`, `l3_resume_noirq()`, `l3_noc_match[]`, and `struct omap_l3` data copied from match-table `.data`.
- Dependencies/integration: depends directly on the static topology tables in `omap_l3_noc.h`; integrates as a platform driver with two IRQs, multiple MMIO resources, DT matching, and optional sleep PM restore.
- Risks/study notes: interrupt masking looks inconsistent with naming in `l3_interrupt_handler()` because `mask_app_bits`/`mask_dbg_bits` are used on the opposite `inttype` branch; `static struct omap_l3 *l3` inside probe is unnecessary shared state; the driver escalates with `WARN(true, ...)`, so noisy or undocumented boot-time conditions can become persistent warnings.

## `sources/bpf-next/drivers/bus/omap_l3_noc.h`
- Purpose: private header defining OMAP L3 NoC register offsets, bit fields, runtime structures, and large SoC-specific topology tables for targets, flag muxes, and masters.
- Important symbols: `struct l3_masters_data`, `struct l3_target_data`, `struct l3_flagmux_data`, `struct omap_l3`, `l3_transaction_type[]`, and the SoC descriptors `omap4_l3_data`, `omap5_l3_data`, `dra_l3_data`, `am4372_l3_data`.
- Dependencies/integration: consumed by `omap_l3_noc.c`; the static tables are the real decode database for IRQ handling, master-name lookup, and per-module error-source routing.
- Risks/study notes: data quality matters here more than algorithmic complexity. Visible oddities include duplicate master IDs in `dra_l3_masters[]`, many `"RESERVED"`/`NULL` target slots, and mutable `char *` fields that are effectively constant data.

## `sources/bpf-next/drivers/bus/omap_l3_smx.c`
- Purpose: OMAP3 L3 SMX error driver. It decodes 64-bit error/status logs from the older OMAP3 interconnect, reports initiator/error/address information, clears agent state, and BUGs on severe timeout classes.
- Important symbols: the inline decoders (`omap3_l3_decode_*()`), `omap3_l3_block_irq()`, `omap3_l3_app_irq()`, and the platform-driver probe/remove pair.
- Dependencies/integration: uses the offset/ID tables from `omap_l3_smx.h`, one MMIO resource, two IRQs, and optional OF match data for `"ti,omap3-l3-smx"`.
- Risks/study notes: `__ffs(status)` is used without an explicit zero-status guard, so spurious IRQs rely on hardware never presenting an empty status; timeout conditions call `BUG_ON`, which is a deliberate crash policy; resource management is older style (`request_irq`, `ioremap`, `kfree`) rather than devm.

## `sources/bpf-next/drivers/bus/omap_l3_smx.h`
- Purpose: private header for OMAP3 L3 SMX register layout, error/status bit definitions, initiator/error enums, agent-base lookup tables, and the controller instance structure.
- Important symbols: `struct omap3_l3`, `enum omap3_l3_initiator_id`, `enum omap3_l3_code`, `omap3_l3_app_bases[]`, `omap3_l3_debug_bases[]`, and the low-level `__raw_readll/__raw_writell` macros.
- Dependencies/integration: `omap_l3_smx.c` depends on these tables to map status bits to block base offsets and to render errors meaningfully.
- Risks/study notes: large static arrays in a header assume single-user inclusion; debug-base coverage is sparse compared with app-base coverage; the header carries its own raw 64-bit IO helpers, which is fragile and architecture-sensitive.

## `sources/bpf-next/drivers/bus/qcom-ebi2.c`
- Purpose: Qualcomm EBI2/XMEM bus configurator. It enables selected chip selects, programs per-CS SLOW/FAST timing registers from DT child properties, then populates child devices.
- Important symbols: `struct cs_data`, `struct ebi2_xmem_prop`, `cs_info[]`, `xmem_props[]`, `qcom_ebi2_setup_chipselect()`, and `qcom_ebi2_probe()`.
- Dependencies/integration: relies on two clocks (`ebi2x`, `ebi2`), two MMIO resources (main and XMEM), DT child nodes with `reg` and `qcom,xmem-*` properties, and OF child population.
- Risks/study notes: probe has no remove path, so clocks remain enabled for device lifetime; early returns from the child loop bypass clock cleanup; property handling is straightforward but silent on missing properties except debug logs, so effective timing comes entirely from register reset defaults when DT is sparse.

## `sources/bpf-next/drivers/bus/qcom-ssc-block-bus.c`
- Purpose: Qualcomm SSC block bring-up shim that sequences clocks, resets, AXI-halt state, clamp overrides, power domains, and child population so an SSC block becomes accessible over AHB.
- Important symbols: `struct qcom_ssc_block_bus_data`, `qcom_ssc_block_bus_init()/deinit()`, power-domain helpers, `qcom_ssc_block_bus_probe()`, and `qcom,halt-regs` parsing.
- Dependencies/integration: uses syscon/regmap for halt registers, six named clocks, two resets, two power domains (`ssc_cx`, `ssc_mx`), two override MMIO resources, and OF child population.
- Risks/study notes: probe ignores the return value of `qcom_ssc_block_bus_init()` and `of_platform_populate()`; many failure/unwind paths use `clk_disable()` after `clk_prepare_enable()`, which is not the symmetric API; there is no child depopulation or controller-specific remove rollback beyond raw deinit and PD detach.

## `sources/bpf-next/drivers/bus/simple-pm-bus.c`
- Purpose: generic “simple power-managed bus” wrapper. It acquires all clocks for a bus node, enables runtime PM, and populates children while staying transparent for certain pure-bus compatibles.
- Important symbols: `struct simple_pm_bus`, `simple_pm_bus_probe()`, runtime/system PM callbacks, `ONLY_BUS`, and `simple_pm_bus_of_match[]`.
- Dependencies/integration: DT-driven platform driver; clocks are managed in bulk with `devm_clk_bulk_get_all()`, children are instantiated via `of_platform_populate()`, and suspend/resume is delegated to runtime PM force helpers.
- Risks/study notes: matching behavior is subtle by design: `"simple-bus"`, `"simple-mfd"`, `"isa"`, and `"arm,amba-bus"` only bind when this driver is the most specific match. `of_platform_populate()` return is ignored, so child population failures do not fail probe.

## `sources/bpf-next/drivers/bus/stm32_dbg_bus.c`
- Purpose: OP-TEE-backed STM32 debug-access bus. A TEE client driver opens a PTA context, while a platform driver registers a firewall controller that grants debug access based on approved profiles and then populates child devices.
- Important symbols: `struct stm32_dbg_bus`, global `stm32_dbg_bus_priv`, `stm32_dbg_pta_open_session()`, `stm32_dbg_bus_grant_access()`, platform probe `stm32_dbg_bus_plat_probe()`, and the TEE client probe/remove pair.
- Dependencies/integration: depends on OP-TEE client APIs, STM32 firewall controller APIs, DT child population, and the PTA UUID in `optee_dbg_bus_id_table[]`. Grant logic is delegated entirely to secure world via `PTA_CMD_GRANT_DBG_ACCESS`.
- Risks/study notes: design assumes a single global instance; platform and TEE drivers are loosely coupled by global state and `-EPROBE_DEFER`; there is no platform-driver remove hook to unregister the firewall controller or depopulate the platform bus, while the TEE remove path depopulates the TEE device instead.

## `sources/bpf-next/drivers/bus/stm32_etzpc.c`
- Purpose: STM32 ETZPC firewall controller. It validates that requested firewall IDs are configured as non-secure and attributed to Cortex-A7, registers itself as a firewall controller, filters/populates bus children, and then instantiates allowed child devices.
- Important symbols: `stm32_etzpc_grant_access()`, `ETZPC_DECPROT`, `ETZPC_HWCFGR`, `ETZPC_PROT_A7NS`, and `stm32_etzpc_probe()`.
- Dependencies/integration: uses STM32 firewall core APIs, one MMIO resource, DT match `"st,stm32-etzpc"`, and `of_platform_populate()` after access filtering.
- Risks/study notes: controller count is derived from hardware fields (`NUM_PER_SEC` + `NUM_AHB_SEC`); on failures after registration or bus population there is no unregister cleanup path; release-access is intentionally a no-op because ETZPC access is purely configuration-based.

## `sources/bpf-next/drivers/bus/stm32_firewall.c`
- Purpose: shared STM32 firewall core. It tracks registered firewall controllers, parses `access-controllers` DT references into `struct stm32_firewall`, exposes grant/release helper APIs, and pre-filters child nodes before platform population.
- Important symbols: controller list and lock, `stm32_firewall_get_firewall()`, `stm32_firewall_grant_access*()`, `stm32_firewall_controller_{register,unregister}()`, and `stm32_firewall_populate_bus()`.
- Dependencies/integration: consumed by controller drivers like ETZPC/RIFSC/debug-bus and by child-device code that wants up-front firewall grants. Parsing relies on `access-controllers`, `#access-controller-cells`, and optional `access-controller-names`.
- Risks/study notes: `stm32_firewall_populate_bus()` mutates the live DT by `of_detach_node(child)` to suppress probing of denied devices; registration lookup matches providers by phandle value; several APIs insist on a non-`U32_MAX` `firewall_id` even when a caller supplies an alternate subsystem ID, which narrows valid use cases.

## `sources/bpf-next/drivers/bus/stm32_rifsc.c`
- Purpose: STM32 RIFSC firewall controller with optional debugfs dumps. It checks security/CID/semaphore state for peripherals, acquires/release semaphores when needed, registers as a firewall controller, filters child nodes, and exposes configuration state in debugfs.
- Important symbols: `stm32_rifsc_grant_access()`, semaphore helpers, `RIFSC_RISC_*` register set, hardware count extraction from `RIFSC_RISC_HWCFGR2`, and `stm32_rifsc_register_debugfs()`.
- Dependencies/integration: uses STM32 firewall core, DT compatibles for MP21/MP25, one MMIO resource, optional debugfs, and static name tables for RISUP/RIMU resources.
- Risks/study notes: visible MP21 workaround forcibly zeroes `nb_risal`; probe has no unregister rollback on later failures; debugfs RIMU dump loops while `rifsc->nb_rimu` is merely nonzero rather than bounded by the actual count, so partial-hardware variants could overreport.

## `sources/bpf-next/drivers/bus/sun50i-de2.c`
- Purpose: minimal Allwinner A64 DE2 bus wrapper. It claims SRAM for the display engine and populates child devices.
- Important symbols: `sun50i_de2_bus_probe()`, `sun50i_de2_bus_remove()`, and the single compatible `"allwinner,sun50i-a64-de2"`.
- Dependencies/integration: depends on `sunxi_sram_claim()/release()` and OF child population; built in rather than loadable via `builtin_platform_driver`.
- Risks/study notes: no child depopulation on remove; otherwise intentionally thin and acts mainly as a resource-enablement shim.

## `sources/bpf-next/drivers/bus/sunxi-rsb.c`
- Purpose: full Allwinner RSB controller and bus core. It implements controller transfer logic, runtime-address assignment, a custom Linux bus for RSB slave devices, regmap support, PM, and DT-driven child enumeration.
- Important symbols: `struct sunxi_rsb`, custom `sunxi_rsb_bus`, `_sunxi_rsb_run_xfer()`, `sunxi_rsb_{read,write}()`, `sunxi_rsb_init_device_mode()`, hardcoded `sunxi_rsb_addr_maps[]`, `sunxi_rsb_device_create()`, and `__devm_regmap_init_sunxi_rsb()`.
- Dependencies/integration: integrates clock/reset/IRQ/runtime PM with a custom bus model, OF child scanning, and regmap. Child drivers register through `sunxi_rsb_driver_register()` and speak via runtime addresses, not DT hardware addresses.
- Risks/study notes: runtime-address support is hardcoded to a small known-device map rather than dynamically allocated from hardware capacity; system sleep and runtime PM both manipulate clock state, so reference-count consistency matters; child registration happens even if the earlier STRA programming failed for some siblings, so bus contents can be partially valid.

## `sources/bpf-next/drivers/bus/tegra-aconnect.c`
- Purpose: Tegra ACONNECT bus power wrapper. It obtains two clocks, enables runtime PM, populates children, and gates clocks during runtime/system suspend.
- Important symbols: `struct tegra_aconnect`, `tegra_aconnect_probe()`, runtime PM callbacks, and the OF match for `"nvidia,tegra210-aconnect"`.
- Dependencies/integration: platform driver using two named clocks (`ape`, `apb2ape`), OF child population, and PM runtime force helpers for system sleep.
- Risks/study notes: remove only disables runtime PM and does not depopulate children; probe does not check `of_platform_populate()` return; otherwise the runtime-PM clock sequencing is straightforward and symmetric.

## `sources/bpf-next/drivers/bus/tegra-gmi.c`
- Purpose: Tegra GMI/SNOR bus driver. It parses one child’s timing/CS configuration from DT, enables/reset-programs the controller, and populates the child device.
- Important symbols: `struct tegra_gmi`, register field macros for `CONFIG/TIMING0/TIMING1`, `tegra_gmi_parse_dt()`, `tegra_gmi_enable()/disable()`, and the OF matches for Tegra20/Tegra30.
- Dependencies/integration: uses one MMIO resource, one clock, one reset, common Tegra OPP init, DT child properties (`nvidia,snor-*`, `reg`/`ranges`), runtime PM for clock gating, and `of_platform_default_populate()`.
- Risks/study notes: only one child device is really supported because address decoding is not implemented; `tegra_gmi_enable()` turns on runtime PM but remove never disables it explicitly; DT parsing mixes `ranges` fallback to `reg`, so binding correctness matters for CS selection.

## `sources/bpf-next/drivers/bus/ti-pwmss.c`
- Purpose: minimal TI PWM Subsystem bus node driver. It enables runtime PM on the parent and populates child devices under the PWMSS node.
- Important symbols: `pwmss_probe()`, `pwmss_remove()`, and the single compatible `"ti,am33xx-pwmss"`.
- Dependencies/integration: platform driver with runtime PM and OF child population only; no MMIO, clocks, or resets handled here.
- Risks/study notes: if child population fails the driver logs `"no child node found"` even though the error could be something else; remove does not depopulate children, so lifecycle management is intentionally delegated elsewhere.
