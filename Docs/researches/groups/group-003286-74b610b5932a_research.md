## `sources/bpf-next/drivers/soc/bcm/brcmstb/biuctrl.c`
- Purpose: early Broadcom STB CPU BIU tuning for supported CPUs/SoCs. It maps the `brcm,brcmstb-cpu-biu-ctrl` block, selects a register layout by CPU compatible, then configures MCP credits/write pairing and RAC prefetch.
- Important symbols: `cpubiuctrl_regs` selects one of `b15_cpubiuctrl_regs`, `b53_cpubiuctrl_regs`, `b53_cpubiuctrl_no_wb_regs`, `a72_cpubiuctrl_regs`; `cbc_readl/cbc_writel` gate access on unavailable offsets and `CONFIG_CACHE_B15_RAC`; `mcp_write_pairing_set()`, `a72_b53_rac_enable_all()`, `mcp_a72_b53_set()` implement the platform tuning.
- Dependencies/integration: depends on DT discovery (`of_find_compatible_node`, `of_get_cpu_node`), family ID helpers from `linux/soc/brcmstb/brcmstb.h`, and registers as `early_initcall`. Optional suspend/resume preservation is wired through `syscore_ops` under `CONFIG_PM_SLEEP`.
- Risks: global state (`cpubiuctrl_base`, `cpubiuctrl_regs`) assumes one matching instance; unsupported CPU compatibles abort setup; hardcoded family whitelist in `a72_b53_mach_compat` constrains tuning; register save/restore loops over all logical slots, so `cbc_readl()` returning `-1` for unsupported regs is an intentional but easy-to-misread behavior.
- Study notes: note the special BCM7260 A0 fallback to `b53_cpubiuctrl_no_wb_regs`; A72 RAC setup differs by forcing 256-byte data prefetch distance bits in `RAC_CONFIG1_REG`.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/common.c`
- Purpose: exposes Broadcom STB `family_id` and `product_id`, then registers a generic Linux SoC device description.
- Important symbols: exported accessors `brcmstb_get_family_id()` and `brcmstb_get_product_id()`; `sun_top_ctrl_match[]` enumerates accepted top-control compatibles; `brcmstb_soc_device_early_init()` reads IDs very early, while `brcmstb_soc_device_init()` formats `family`, `soc_id`, and `revision`.
- Dependencies/integration: DT mapping via `of_find_matching_node`/`of_iomap`; `sys_soc` for `soc_device_register`; `arch_initcall` relies on the earlier `early_initcall` having populated the globals.
- Risks: IDs are process-global and immutable after early init; string formatting heuristics (`>> 16` vs `>> 8`) are encoded inline without comments beyond usage; allocation failure paths free strings manually.
- Study notes: this file is the source of `brcmstb_get_family_id()` used by `biuctrl.c`.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/Makefile`
- Purpose: builds the BMIPS/Broadcom STB MIPS power-management objects when `CONFIG_BMIPS_GENERIC` is enabled.
- Important symbols/config: `obj-$(CONFIG_BMIPS_GENERIC) += s2-mips.o s3-mips.o pm-mips.o`.
- Dependencies/integration: ties the C driver and both assembly suspend helpers into one feature set.
- Risks: no independent Kconfig here; object inclusion is entirely controlled elsewhere.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm-mips.c`
- Purpose: BMIPS-specific suspend/standby/S5 orchestration for Broadcom STB, including AON handshake, CP0 context save/restore, MEMC state handling, and registration of suspend callbacks.
- Important symbols: `struct brcmstb_pm_control ctrl` holds mapped AON/timer/MEMC bases; `brcmstb_pm_handshake()`, `brcmstb_pm_s2()`, `brcmstb_pm_s3()`, `brcmstb_pm_s5()` implement power states; `brcmstb_pm_ops` exposes `.enter/.valid`.
- Dependencies/integration: depends heavily on `pm.h` register definitions and the assembly entry points `brcm_pm_do_s2`, `brcm_pm_do_s3`, `s3_reentry`; maps DT nodes for `brcmstb-aon-ctrl`, DDR PHY, MEMC arbiter, timers; registers with `suspend_set_ops()` and `pm_power_off`.
- Risks: several paths assume `memcs[0]` exists; S3 only snapshots one arbiter (`memc0_rts`), despite allowing multiple MEMCs; lots of raw MMIO and IRQ disabling with minimal validation; cleanup logic returns `PTR_ERR(base)` from whichever mapping failed, so error provenance depends on last assignment.
- Study notes: `brcmstb_pm_standby()` switches exception vectors to `BMIPS_WARM_RESTART_VEC` before entering low power, then restores normal runtime vectoring on resume.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/pm.h`
- Purpose: shared PM register offsets, bitfields, and cross-language declarations for Broadcom STB AON/PM support.
- Important symbols: AON register offsets (`AON_CTRL_PM_CTRL`, `AON_CTRL_PM_INITIATE`, etc.), PM bit masks (`PM_COLD_CONFIG`, `PM_WARM_CONFIG`, `PM_S2_COMMAND`, method-1 variants), and MIPS assembly prototypes.
- Dependencies/integration: consumed by both `pm-mips.c` and `s2-mips.S`/`s3-mips.S`; the `#ifndef CONFIG_MIPS` branch exposes a different ABI for non-MIPS builds.
- Risks: the header mixes generic PM definitions with MIPS-only ABI, so consumers need to respect `CONFIG_MIPS`; the trailing `#endif` before the include guard close is slightly terse but balanced.
- Study notes: `M1_PM_*` masks are defined here but not used in the visible MIPS path.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s2-mips.S`
- Purpose: assembly implementation of S2 standby entry/resume for BMIPS, designed to avoid stack-heavy calling conventions and to lock critical code into I-cache.
- Important symbols: `LEAF(brcm_pm_do_s2)` consumes a 6-word parameter array; it locks both itself and the warm restart vector in I-cache, issues `PM_S2_COMMAND`, waits for interrupt, polls DDR PLL lock, delays via TIMER1, then powers back up and unlocks cache lines.
- Dependencies/integration: called from `brcmstb_pm_s2()` in `pm-mips.c`; uses offsets and constants from `pm.h` plus BMIPS restart-vector symbols from architecture code.
- Risks: hardcoded 27,000-tick delay assumes a specific timer rate; all parameters are treated as `u32`, which is intentional for MIPS here but ABI-sensitive; correctness depends on cache-control opcodes and exception-vector residency.
- Study notes: the code saves/restores only selected callee-saved registers and CP0 status, relying on the surrounding C path for higher-level state.

## `sources/bpf-next/drivers/soc/bcm/brcmstb/pm/s3-mips.S`
- Purpose: assembly deep-standby (S3) transition and warm re-entry path for BMIPS.
- Important symbols: `gp_regs` buffer is populated with GPRs plus saved `CP0_STATUS`; `s3_reentry` label is stored in AON SRAM by C code; `PM_WARM_CONFIG` powers down, then re-entry clears branch prediction structures, resets MMU basics, calls `plat_wired_tlb_setup`, restores saved registers, and returns.
- Dependencies/integration: entered from `brcm_pm_do_s3()` call in `pm-mips.c`; `s3_reentry` address is written by `brcmstb_pm_s3()` for firmware/hardware resume routing.
- Risks: only a narrow architectural state subset is handled in assembly; assumes `gp_regs` storage survives and is cache-written back before standby; resume path depends on BMIPS-specific CP0 registers and warm restart vector semantics.
- Study notes: cache writeback explicitly flushes at least 64 bytes around `gp_regs`, matching the saved register block.

## `sources/bpf-next/drivers/soc/canaan/Kconfig`
- Purpose: Kconfig entry for the Kendryte K210 system-controller driver.
- Important symbols/config: `SOC_K210_SYSCTL` depends on `RISCV`, `SOC_CANAAN_K210`, `OF`, and `COMMON_CLK_K210`; selects `PM` and `MFD_SYSCON`; defaults to `SOC_CANAAN_K210`.
- Dependencies/integration: configuration gates `k210-sysctl.o`.
- Risks: tight dependency on `COMMON_CLK_K210` means this driver is not standalone.

## `sources/bpf-next/drivers/soc/canaan/Makefile`
- Purpose: build glue for the K210 system-controller driver.
- Important symbols/config: `obj-$(CONFIG_SOC_K210_SYSCTL) += k210-sysctl.o`.
- Dependencies/integration: directly tied to the Kconfig symbol.
- Risks: none beyond config coupling.

## `sources/bpf-next/drivers/soc/canaan/k210-sysctl.c`
- Purpose: platform driver plus early SoC init hook for the Kendryte K210 system controller, mainly to ensure clock initialization happens early enough for SRAM use.
- Important symbols: `k210_sysctl_probe()` enables the bus clock and populates child devices; `k210_soc_early_init()` ioremaps fixed physical SYSCTL base `0x50440000`, calls `k210_clk_early_init()`, then unmaps; `builtin_platform_driver()` and `SOC_EARLY_INIT_DECLARE()` register both phases.
- Dependencies/integration: depends on common clock framework, DT compatible `canaan,k210-sysctl`, and the external `k210_clk_early_init()` helper from `<soc/canaan/k210-sysctl.h>`.
- Risks: early init uses hardcoded MMIO base/size instead of DT; probe enables the clock but visible code never disables it, implying permanent enablement is expected.
- Study notes: this file has two lifecycles: fixed-address early clock bring-up and later DT-driven child population.

## `sources/bpf-next/drivers/soc/cirrus/Kconfig`
- Purpose: enables the Cirrus EP93xx SoC support driver on `ARCH_EP93XX`.
- Important symbols/config: `EP93XX_SOC` selects `SOC_BUS` and `AUXILIARY_BUS`, defaults `y`.
- Dependencies/integration: intended to support locked register access for reset, pinctrl, and clock auxiliary devices.
- Risks: feature is architecture-scoped; no module option.

## `sources/bpf-next/drivers/soc/cirrus/Makefile`
- Purpose: always builds the EP93xx SoC driver inside this directory when architecture scope includes it.
- Important symbols/config: `obj-y += soc-ep93xx.o`.
- Dependencies/integration: unconditional within the directory.
- Risks: relies on upper-level make/Kconfig gating.

## `sources/bpf-next/drivers/soc/cirrus/soc-ep93xx.c`
- Purpose: EP93xx system-controller driver that registers SoC metadata and spawns auxiliary devices for pinctrl, clock, and reset using a shared software-unlock-aware regmap wrapper.
- Important symbols: `ep93xx_regmap_write()`/`ep93xx_regmap_update_bits()` perform the mandatory `0xAA` SWLOCK write; `ep93xx_adev_alloc()` packages `map`, `base`, lock, and callbacks into `struct ep93xx_regmap_adev`; `ep93xx_syscon_probe()` registers SoC info and auxiliary controllers.
- Dependencies/integration: depends on syscon/regmap, DT match data for model selection, `linux/soc/cirrus/ep93xx.h` types/macros, and auxiliary bus registration. `pinctrl_names[]` is indexed by `enum ep93xx_soc_model`.
- Risks: auxiliary registration failures are logged but do not abort probe; correctness depends on model enum values aligning with `pinctrl_names[]`; SoC revision decoding is table-driven and returns `"unknown"` for unmapped revisions.
- Study notes: revision `E2` selects a different clock auxiliary device name (`clk-ep93xx.e2`) because SSP clock behavior changes.

## `sources/bpf-next/drivers/soc/dove/Makefile`
- Purpose: build glue for Marvell Dove PMU support.
- Important symbols/config: `obj-y += pmu.o`.
- Dependencies/integration: unconditional within the directory.
- Risks: none in isolation.

## `sources/bpf-next/drivers/soc/dove/pmu.c`
- Purpose: Marvell Dove PMU driver implementing reset-controller support, generic power domains, and a chained IRQ controller for PMU events.
- Important symbols: `struct pmu_data` owns shared MMIO/IRQ/reset state; `pmu_reset_*()` exports reset bits in `PMC_SW_RST`; `pmu_domain_power_on/off()` implement the old Dove power sequencing; `dove_init_pmu_irq()` builds a linear IRQ domain and generic chip; `dove_init_pmu()` parses DT domains and registers genpd providers.
- Dependencies/integration: depends on DT node `marvell,dove-pmu`, generic PM domain APIs, generic IRQ-chip/domain infrastructure, optional `CONFIG_RESET_CONTROLLER`, and legacy init entry `dove_init_pmu_legacy()` for non-DT setup.
- Risks: comment explicitly notes PMU interrupt clear is not race-free because `PMC_IRQ_CAUSE` is RW rather than RW0C; many allocations are permanent `kzalloc_obj()` with no visible teardown on DT init path; domain registration tolerates partial failures and keeps going.
- Study notes: DT parsing of `resets` is done manually so power-domain setup still works when reset-controller support is not built.

## `sources/bpf-next/drivers/soc/fsl/Kconfig`
- Purpose: top-level Kconfig menu for NXP/Freescale QorIQ SoC drivers and DPAA-related subsystems.
- Important symbols/config: `FSL_GUTS`, `FSL_MC_DPIO`, `DPAA2_CONSOLE`, and `FSL_RCPM`; also sources `qbman/Kconfig` and `qe/Kconfig`.
- Dependencies/integration: `FSL_MC_DPIO` selects `SOC_BUS`, `FSL_GUTS`, `DIMLIB`; `DPAA2_CONSOLE` is OF/LayerScape-oriented; `FSL_RCPM` is ARM/ARM64 sleep support.
- Risks: `FSL_GUTS` is a hidden bool selected by other features, so it may be enabled indirectly.

## `sources/bpf-next/drivers/soc/fsl/Makefile`
- Purpose: build routing for Freescale/NXP SoC drivers in this subtree.
- Important symbols/config: wires `qbman/`, `qe/`, `rcpm.o`, `guts.o`, `dpio/`, and `dpaa2-console.o` behind their Kconfig symbols.
- Dependencies/integration: directory-level composition for all visible FSL SoC blocks.
- Risks: none beyond config fan-out.

## `sources/bpf-next/drivers/soc/fsl/dpaa2-console.c`
- Purpose: exposes MC and AIOP firmware log buffers as misc character devices.
- Important symbols: `struct log_header` describes the shared-memory ring; `get_mc_fw_base_address()` reconstructs firmware base from low/high registers; `dpaa2_generic_console_open()` validates magic words and initializes ring pointers; `dpaa2_console_read()` performs wrap-aware reads from MMIO into userspace.
- Dependencies/integration: platform driver matched by `fsl,dpaa2-console`, one MMIO resource for firmware-base registers, and two misc devices `/dev/dpaa2_mc_console` and `/dev/dpaa2_aiop_console`.
- Risks: ring consistency is read locklessly from live firmware memory; `end_of_data == cur_ptr` is treated as EOF, which may race with writers; repeated `ioremap()` on open makes access simple but per-open expensive.
- Study notes: MC and AIOP logs share logic but differ in magic word and offset/size constants.

## `sources/bpf-next/drivers/soc/fsl/dpio/Makefile`
- Purpose: builds the DPAA2 DPIO driver stack as a composite object.
- Important symbols/config: `fsl-mc-dpio-objs := dpio.o qbman-portal.o dpio-service.o dpio-driver.o`.
- Dependencies/integration: only built under `CONFIG_FSL_MC_DPIO`.
- Risks: object grouping shows the layering: MC command API, portal engine, service layer, and MC bus driver.

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-cmd.h`
- Purpose: on-wire MC command/response layout and command IDs for the DPIO object.
- Important symbols: version constants `DPIO_VER_MAJOR/MINOR`; command encoding macros `DPIO_CMD()` and `DPIO_CMDID_*`; packed command structs `dpio_cmd_open`, `dpio_rsp_get_attr`, and `dpio_stashing_dest`.
- Dependencies/integration: consumed by `dpio.c` to serialize MC commands; relies on little-endian fixed-width fields.
- Risks: ABI-sensitive header; any field/order change would break firmware communication.
- Study notes: `channel_mode` in `dpio_rsp_get_attr` is masked by `DPIO_CHANNEL_MODE_MASK` in the C wrapper.

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-driver.c`
- Purpose: FSL MC bus driver that discovers DPIO objects, configures them via MC commands, maps portal memory, creates the runtime `dpaa2_io` object, and wires interrupts/CPU affinity.
- Important symbols: `struct dpio_priv`; `dpaa2_dpio_get_cluster_sdest()` encodes SoC-specific stash-destination policy using `soc_device_match`; `dpaa2_dpio_probe()` sequences portal allocation, `dpio_open/reset/get_attributes/enable`, CPU assignment, memory mapping, IRQ allocation, and `dpaa2_io_create()`.
- Dependencies/integration: depends on MC bus/device APIs, the service layer in `dpio-service.c`, portal code in `qbman-portal.c`, and SoC family strings published by `guts.c`.
- Risks: `cpus_unused_mask` is a simple global allocator over online CPUs and rejects more DPIOs than CPUs; stashing-destination selection hard-fails unknown SoC families only by logging and skipping; error unwinding is nontrivial and one label ordering (`err_dpaa2_io_create` before unregister) is worth checking when reading.
- Study notes: region-count split determines whether CENA mapping uses WC classic mapping or WB DDR-backed mode.

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-service.c`
- Purpose: high-level runtime service API around a QBMan software portal, exported to other drivers via `soc/fsl/dpaa2-io.h`.
- Important symbols: `struct dpaa2_io` holds portal descriptors, locks, notification list, DIM state, and counters; `service_select*()` implement CPU-affine or round-robin portal selection; exported APIs cover notification registration/rearm, pull dequeue, enqueue, buffer acquire/release, store management, queue/buffer-pool queries, and IRQ coalescing/DIM updates.
- Dependencies/integration: thin wrapper over `qbman_swp_*` operations from `qbman-portal.*`; uses `device_link_add()` when binding notification producers to a DPIO service; DIM integration comes from `linux/dim.h`.
- Risks: `service_select()` assumes `dpio_list` is non-empty and directly dereferences `dpio_list.next`; `dpaa2_io_service_deregister()` ignores its `service` argument and uses `ctx->dpio_private`; portal list/array lifetime is manual, and `dpaa2_io_down()` frees the object without an explicit `qbman_swp_finish()` in visible code.
- Study notes: adaptive coalescing is software-only state toggling on `d->swp->use_adaptive_rx_coalesce`; actual timer programming happens through `dpaa2_io_set_irq_coalescing()`.

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio.c`
- Purpose: management-complex command wrapper for DPIO object lifecycle and attributes.
- Important symbols: `dpio_open/close/enable/disable/get_attributes/reset/get_api_version/set_stashing_destination`; all use `struct fsl_mc_command` plus `mc_encode_cmd_header()` and `mc_send_command()`.
- Dependencies/integration: serializes/deserializes layouts from `dpio-cmd.h`; called by the probe/remove logic in `dpio-driver.c`.
- Risks: thin wrappers assume firmware ABI stability; almost no local validation beyond command send result.
- Study notes: `dpio_get_attributes()` copies portal offsets, QBMan version, and clock into the host-side `struct dpio_attr`.

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio.h`
- Purpose: public internal header for the DPIO MC command wrapper API.
- Important symbols: `enum dpio_channel_mode`, `struct dpio_cfg`, `struct dpio_attr`, and function prototypes for open/close/enable/disable/query/reset/stashing.
- Dependencies/integration: used by the driver layer and likely other local MC-related code.
- Risks: ABI-facing field semantics are documented here but enforced in firmware.
- Study notes: `qbman_portal_ce_offset/ci_offset` are attributes, but the visible probe path maps regions directly from MC device resources instead.

## `sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.c`
- Purpose: core QBMan software-portal implementation for DPAA2 DPIO, including enqueue/dequeue/release/acquire rings, management commands, push/pull configuration, notification control, FQ/BP queries, and IRQ coalescing.
- Important symbols: `struct qbman_swp` state is initialized by `qbman_swp_init()`; function-pointer dispatch (`qbman_swp_enqueue_ptr`, `*_pull_ptr`, `*_dqrr_next_ptr`, `*_release_ptr`) switches between direct and memory-backed portal modes based on QMan revision; `qbman_swp_mc_*()` provides the management-command protocol; `qbman_swp_dqrr_next_*()` and `qbman_result_has_new_result()` implement DQ result handling.
- Dependencies/integration: heavily coupled to `qbman-portal.h` structures/macros and to hardware register layout; used by `dpio-service.c`.
- Risks: global function pointers are mutated in `qbman_swp_init()`, so mixed portal revisions in one kernel would share the last-selected implementation; ring accounting and memory barriers are delicate; reset-bug workaround paths are easy to regress.
- Study notes: QMan revision `>= 5000` flips to memory-backed mode, larger EQCR ring size, and runtime-triggered command submission.

## `sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.h`
- Purpose: public internal interface and data-structure definitions for QBMan software portals.
- Important symbols: portal descriptor/state structs (`qbman_swp_desc`, `qbman_swp`), descriptor layouts (`qbman_pull_desc`, `qbman_eq_desc`, `qbman_release_desc`), inline helpers for result classification and FQ/CDAN control, and query result structs.
- Dependencies/integration: shared by `qbman-portal.c` and `dpio-service.c`; imports frame-descriptor types from `soc/fsl/dpaa2-fd.h`.
- Risks: many helpers are inline ABI around packed hardware layouts; the API exposes low-level semantics like valid bits and queue/channel IDs directly.
- Study notes: `qbman_swp_mc_complete()` is simple busy-polling with a fixed loop count of 2000 iterations.

## `sources/bpf-next/drivers/soc/fsl/guts.c`
- Purpose: identifies QorIQ SoC family/revision/serial information from the GUTS/DCFG block and registers it on the Linux SoC bus.
- Important symbols: `fsl_soc_die[]` maps SVR masks to die names; `fsl_guts_get_soc_uid()` optionally reads a unique ID from an SFP block; `fsl_guts_init()` maps DCFG, reads SVR with optional little-endian access, formats `soc_device_attribute`, and registers it.
- Dependencies/integration: DT matching via `fsl_guts_of_match[]`; `linux/fsl/guts.h` provides `struct ccsr_guts`; `soc_device_match()` consumers like `dpio-driver.c` depend on the resulting family strings.
- Risks: family matching is string-based and table-maintained; serial number support exists only for visibles like LS1028A via `match->data`; manual allocation/freeing on error.
- Study notes: this file is the bridge from raw SVR to the user-visible `family` strings later used for DPIO stashing policy.

## `sources/bpf-next/drivers/soc/fsl/qbman/Kconfig`
- Purpose: configuration menu for the DPAA1 framework, BMan/QMan drivers, and their self-tests.
- Important symbols/config: `FSL_DPAA` gates the framework; `FSL_DPAA_CHECKING` enables extra assertions; `FSL_BMAN_TEST`, `FSL_BMAN_TEST_API`, `FSL_QMAN_TEST`, `FSL_QMAN_TEST_API`, `FSL_QMAN_TEST_STASH` control self-tests.
- Dependencies/integration: requires 64-bit DMA addresses and BookE/LayerScape/COMPILE_TEST context.
- Risks: test options assume affine portals and real hardware behavior; enabling checking can affect performance.

## `sources/bpf-next/drivers/soc/fsl/qbman/Makefile`
- Purpose: build composition for DPAA1 BMan/QMan core code and optional tests.
- Important symbols/config: core objects `bman_ccsr.o qman_ccsr.o bman_portal.o qman_portal.o bman.o qman.o dpaa_sys.o`; test object groupings for BMan and QMan.
- Dependencies/integration: driven by `CONFIG_FSL_DPAA` and test symbols.
- Risks: indicates large subsystem layering not fully present in this subset.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman.c`
- Purpose: DPAA1 Buffer Manager portal runtime: portal register model, release-command ring (RCR), management-command interface, IRQ handling for portal-local events, pool allocation, and buffer acquire/release APIs.
- Important symbols: low-level structs `bm_rcr`, `bm_mc`, `bm_portal`; `bman_create_affine_portal()` and `portal_isr()` manage per-CPU portals; exported APIs `bman_new_pool()`, `bman_free_pool()`, `bman_release()`, `bman_acquire()`, `bman_get_bpid()`.
- Dependencies/integration: uses shared helpers from `bman_priv.h`/`dpaa_sys.h`, pool ID allocator `bm_bpalloc` from `bman_ccsr.c`, and per-CPU affine portals created by `bman_portal.c`.
- Risks: heavy dependence on cache-coherent vs cache-inhibited access patterns and valid-bit ring protocols; `get_affine_portal()` requires affine per-CPU portals to exist; timeouts in release/acquire paths are fixed microsecond loops.
- Study notes: API tests later rely on `bman_ip_rev` because revision 2.0/2.1 mask buffer addresses to 40 bits.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_ccsr.c`
- Purpose: global BMan CCSR driver for hardware discovery, FBPR private-memory setup, error IRQ handling, and BPID allocator pool creation.
- Important symbols: `bman_ip_rev` export; `bm_set_memory()` programs or validates FBPR base/size; `qbman_init_private_mem()` is used to obtain reserved memory; `fsl_bman_probe()` reads hardware revision, configures FBPR, requests the error IRQ, enables interrupts, and seeds `bm_bpalloc`.
- Dependencies/integration: platform driver bound to `fsl,bman`; shares globals with portal/runtime code; reserved-memory behavior comes from `dpaa_sys.c`.
- Risks: FBPR base cannot be changed once programmed, so kexec/reprobe handling uses `__bman_requires_cleanup`; error IRQ enablement is broad (`0xffffffff`) except BSCN masking; behavior depends on exact IP revision matching.
- Study notes: `bman_is_probed()` returns `-1/0/1` style state, which the portal probe uses for deferral/failure logic.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_portal.c`
- Purpose: platform driver for DPAA1 BMan portals, assigning portals to CPUs, creating affine portals, handling CPU hotplug affinity changes, and optionally performing post-kexec cleanup.
- Important symbols: `affine_bportals[]`, `portal_cpus`, `__bman_portals_probed`; `bman_portal_probe()` maps CE/CI resources, assigns a CPU, initializes the portal via `init_pcfg()`, and on first full probe may drain all pools if cleanup is required.
- Dependencies/integration: waits for `bman_ccsr` via `bman_is_probed()`; uses `bman_create_affine_portal()` from `bman.c`; registers CPU hotplug callbacks with `cpuhp_setup_state_nocalls()`.
- Risks: CPU assignment is first-zero in a global cpumask, so portal-to-CPU mapping is order-dependent; if more portals than CPUs exist, extras are left unassigned; cleanup drains all `BM_POOL_MAX` pools, which is intrusive but intentional for stale hardware state.
- Study notes: resource 0/1 are interpreted as CE/CI portal mappings using `DPAA_PORTAL_CE/CI`.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_priv.h`
- Purpose: internal shared declarations for the DPAA1 BMan implementation.
- Important symbols: revision constants `BMAN_REV10/20/21`; `struct bm_portal_config`; portal IRQ source bits `BM_PIRQ_RCRI`; declarations for portal creation, IRQ source enablement, cleanup helpers, and pool shutdown.
- Dependencies/integration: included by core BMan sources and tests; pulls in `dpaa_sys.h` and the public `<soc/fsl/bman.h>`.
- Risks: internal API assumes callers understand affine-portal lifetime and CPU-online caveats.
- Study notes: comments clarify that some APIs may be used before the affine CPU is online.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_test.c`
- Purpose: simple module wrapper that runs BMan self-tests at module init when enabled.
- Important symbols: `test_init()` conditionally calls `bman_test_api()` under `CONFIG_FSL_BMAN_TEST_API`.
- Dependencies/integration: depends on test implementation in `bman_test_api.c`.
- Risks: no runtime gating beyond Kconfig; init-time failures only surface through warnings/logs in the test body.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_test.h`
- Purpose: shared header for BMan self-tests.
- Important symbols: includes `bman_priv.h` and declares `bman_test_api()`.
- Dependencies/integration: used by the test module wrapper and implementation.
- Risks: minimal.

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_test_api.c`
- Purpose: functional API self-test for BMan pool create/release/acquire semantics.
- Important symbols: `NUM_BUFS`, `LOOPS`, and `BMAN_TOKEN_MASK`; `bufs_init()`, `bufs_cmp()`, `bufs_confirm()`; `bman_test_api()` creates a pool, releases buffers in batches, reacquires them, and validates one-to-one recovery.
- Dependencies/integration: exercises exported `bman_new_pool()`, `bman_release()`, `bman_acquire()`, and `bman_free_pool()`, with behavior conditioned by `bman_ip_rev`.
- Risks: uses synthetic buffer addresses, so revision-specific address masking must be accounted for; failures mostly manifest as warnings and logs rather than structured test output.
- Study notes: comparison logic explicitly documents the 40-bit-address limitation on BMan revisions 2.0/2.1.

## `sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.c`
- Purpose: shared helper for DPAA reserved-memory discovery and kexec-stable `reg` property injection.
- Important symbols: `qbman_init_private_mem()` looks up `memory-region` phandles or a fallback compatible node, extracts `reserved_mem` base/size, and if needed adds a synthetic `reg` property with 64-bit address/size cells.
- Dependencies/integration: used by `bman_ccsr.c` and likely companion QMan code to obtain immutable private-memory windows.
- Risks: mutates the device tree at runtime with `of_add_property()`; assumes a 4-cell `reg` encoding; if no `memory-region` and no fallback compatible exist, callers fail probe.
- Study notes: the explicit comment explains why the DMA API is not used: the reserved region may lack `struct page` backing.

## `sources/bpf-next/drivers/soc/fsl/qbman/dpaa_sys.h`
- Purpose: shared DPAA utility header covering cache maintenance helpers, portal constants, assertions, ring math, reserved-memory API, and IRQ affinity helper.
- Important symbols: `DPAA_PORTAL_CE/CI`, `dpaa_flush/invalidate/touch_ro`, `DPAA_ASSERT`, `dpaa_cyc_diff()`, `DPAA_GENALLOC_OFF`, `QBMAN_MEMREMAP_ATTR`, `dpaa_set_portal_irq_affinity()`.
- Dependencies/integration: foundational header for BMan/QMan portal code and reserved-memory setup.
- Risks: cache helper semantics depend on architecture (`CONFIG_PPC` vs others); `dpaa_set_portal_irq_affinity()` silently picks any online CPU if requested CPU is invalid/offline.
- Study notes: this header encodes the CE-vs-CI portal mapping model shared across the DPAA1 code.
