## `sources/bpf-next/drivers/memory/tegra/tegra210-emc.h`
- Purpose: shared register map, timing-table schema, and helper API for the Tegra210 EMC driver family; this is the contract between SoC-specific EMC code and the generic clock/training logic.
- Important symbols: hundreds of `EMC_*` register offsets/bitfields; index enums like `burst_regs_list` and `trim_regs_list` define positional meaning inside serialized timing tables; size constants such as `BURST_REGS_SIZE`, `TRIM_REGS_SIZE`, `DRAM_CLKTREE_NUM` constrain table parsing and array layout.
- Core data structures: `tegra210_emc_timing` is the full per-frequency timing/training payload; `tegra210_emc_table_register_offsets` maps serialized table indexes to hardware offsets; `tegra210_emc` is the runtime controller state including mapped registers, training timers, selected timing tables, debugfs limits, and provider hookup.
- Dependencies: Linux clock, MMIO, platform, timer, spinlock, atomic, and Tegra MC/clock infrastructure via forward-declared `struct tegra_mc` and `tegra210_clk_emc_provider`.
- Integration role: consumers use the inline MMIO helpers, table metadata, and exported function prototypes to perform DVFS clock changes, DLL control, mode register reads, refresh mode changes, and periodic compensation.
- Risks: table/index enums must stay aligned with firmware/DT timing blob layout; the many shift/mask macros make off-by-one and wrong-field programming easy; helper `ccfifo_writel()` depends on exact stall/address encoding; `div_o3()` rounds up manually and is timing-critical.
- Study notes: follow how `*_INDEX` enums correspond to array positions inside `tegra210_emc_timing`; the `sequence` abstraction suggests revision-specific clock-change flows live in separate source files like `tegra210-emc-r21021.c`.

## `sources/bpf-next/drivers/memory/tegra/tegra210-mc.h`
- Purpose: Tegra210 memory-controller register definitions not already covered by generic `mc.h`, mainly latency-allowance and arbitration-related offsets.
- Important symbols: `MC_LATENCY_ALLOWANCE_*` registers for many clients, plus EMEM arbitration/PTSA/DHYST registers such as `MC_EMEM_ARB_TIMING_RFCPB`, `MC_PTSA_GRANT_DECREMENT`, and `MC_EMEM_ARB_DHYST_*`.
- Dependencies: includes local `mc.h`, so these offsets extend the generic Tegra MC core rather than forming a standalone driver API.
- Integration role: used by Tegra210 MC/EMC code when programming per-client latency allowance and memory arbitration parameters during bandwidth or timing updates.
- Risks: header is purely numeric definitions, so correctness depends entirely on matching TRM values; no type safety or namespacing beyond macros.
- Study notes: several offsets line up with client `.regs.la.reg` fields in `tegra210.c`, so the two files should be read together.

## `sources/bpf-next/drivers/memory/tegra/tegra210.c`
- Purpose: SoC-description file for the Tegra210 memory controller and SMMU integration; it contains no control flow beyond static data wiring.
- Important symbols: `tegra210_mc_clients[]` enumerates MC clients with IDs, swgroups, SMMU bit locations, and latency-allowance registers/defaults; `tegra210_swgroups[]`, `tegra210_groups[]`, and `tegra210_smmu_soc` define SMMU topology; `tegra210_mc_resets[]` defines reset controls; `tegra210_mc_soc` is the final exported SoC descriptor.
- Dependencies: DT binding IDs from `dt-bindings/memory/tegra210-mc.h`; generic Tegra MC core from `mc.h`; common reset ops, IRQ handlers, MC ops, and register layouts come from other Tegra files.
- Integration role: generic Tegra MC code consumes `tegra210_mc_soc` to enumerate clients, configure SMMU ownership, apply interrupt masks, expose resets, and use common IRQ handlers/ops.
- Risks: client tables must stay sorted and numerically consistent with DT binding IDs and hardware register layout; incorrect `la.reg`/`shift`/`def` values silently misprogram QoS; some GPU SMMU bits are marked read-only, so generic code must respect that.
- Study notes: useful as a data dictionary for translating MC client IDs seen in fault logs into functional blocks; compare with Tegra30/Tegra234 files to see how the descriptor model evolved.

## `sources/bpf-next/drivers/memory/tegra/tegra234.c`
- Purpose: Tegra234 MC SoC description plus ICC-to-BPMP bandwidth manager glue.
- Important symbols: `tegra234_mc_clients[]` maps MC client IDs to names, SIDs, BPMP interconnect IDs, traffic types, and SID override/security registers; `tegra234_mc_icc_set()` packages bandwidth requests into `MRQ_BWMGR_INT`; `tegra234_mc_icc_aggregate()` adjusts aggregate peak bandwidth for CPU clusters; `tegra234_mc_soc` exports the SoC descriptor.
- Dependencies: Tegra BPMP messaging, Linux interconnect framework, `linux/tegra-icc.h`, DT binding IDs, and generic Tegra MC helpers from `mc.h`.
- Integration role: on Tegra234, the MC driver delegates EMC/LA/PTSA programming to BPMP firmware rather than touching QoS registers directly; the SoC descriptor also configures IRQ masks and channel/carveout capabilities.
- Risks: `tegra234_mc_icc_set()` is a firmware ABI boundary, so structure layout and BPMP IDs must stay exact; returning success when `bwmgr_mrq_supported` is false means some platforms may silently skip runtime bandwidth programming; CPU-cluster peak scaling by `num_channels` is policy-sensitive.
- Study notes: unlike Tegra210/Tegra30, this file is sparse on raw register details and rich in firmware-facing IDs, indicating a shift from kernel-owned MC policy to BPMP-managed policy.

## `sources/bpf-next/drivers/memory/tegra/tegra264-bwmgr.h`
- Purpose: symbolic BPMP bandwidth-manager client IDs for Tegra264.
- Important symbols: `TEGRA264_BWMGR_*` constants enumerate firmware-facing bandwidth clients for ICC primary/debug, CPU clusters, display, VI, APE, GPU, PCIe, SDMMC, media engines, and other accelerators.
- Dependencies: none besides inclusion by Tegra264 MC code.
- Integration role: `tegra264.c` uses these constants as `bpmp_id` values when constructing `mrq_bwmgr_int_request` messages.
- Risks: these numbers are firmware ABI, so renumbering would break BPMP coordination even though the header itself is simple.
- Study notes: this header decouples device-tree memory client IDs from bandwidth-manager IDs; that separation matters when reading `tegra264_mc_clients[]`.

## `sources/bpf-next/drivers/memory/tegra/tegra264.c`
- Purpose: Tegra264 MC SoC description with BPMP ICC support and substantially expanded interrupt/fault decoding for MCF/HUB/HUBC/SBS/channel error blocks.
- Important symbols: `tegra264_mc_clients[]` maps visible MC clients to BPMP bandwidth classes; `tegra264_mc_icc_set()` mirrors Tegra234’s BPMP bandwidth request flow; `mcf_log_fault()` and `hub_log_fault()` decode interrupt bits into client/address/error descriptions; `handle_*_irq()` functions partition interrupts by fabric block; `tegra264_mc_regs`, `tegra264_mc_intmasks[]`, and `tegra264_mc_soc` define the platform contract.
- Dependencies: DT bindings, Tegra ICC, BPMP, generic MC core, and many register/bit macros from `mc.h`/other included Tegra headers.
- Integration role: this is both a static descriptor and the platform-specific IRQ frontend for a newer, multi-block MC fabric. Generic MC code uses the exported `tegra264_mc_soc`, but interrupt handling is largely specialized here.
- Risks: fault decoding walks `mc->soc->clients` linearly for every interrupt; error description arrays are sparse and can yield NULL/`unknown`; `handle_hub_irq()` trusts hub index bits from hardware and maps them through `mc_hubc_aperture_number`; incorrect mask/register pairing would misclear or misreport errors.
- Study notes: compare with Tegra234 to see the jump in in-kernel error visibility; this file is the best reference for Tegra264 MC interrupt topology and status-register semantics.

## `sources/bpf-next/drivers/memory/tegra/tegra30-emc.c`
- Purpose: full Tegra30 external memory controller driver, handling DT timing-table ingestion, clock-rate transitions, EMC/MC synchronization, interrupt handling, debugfs controls, and ICC provider registration.
- Important symbols: `emc_timing_registers[]` defines the serialized DT timing register order; `struct emc_timing` holds one EMC frequency point; `struct tegra_emc` is the runtime state; `emc_prepare_timing_change()` and `emc_complete_timing_change()` implement the clock-change handshake; `emc_round_rate()` constrains rate selection to valid timings; debugfs files `available_rates`, `min_rate`, `max_rate` expose user control.
- Dependencies: Tegra MC core, Tegra clock APIs, OPP framework, Linux interconnect provider APIs, DT timing properties, JEDEC LPDDR helpers, and a platform IRQ.
- Integration role: this driver is the active EMC policy engine for Tegra30. It consumes MC timing info, coordinates MC arbiter setup through `tegra_mc_write_emem_configuration()`, exposes an ICC provider for DRAM bandwidth consumers, and uses clock notifiers to bracket clock changes.
- Risks: timing changes intentionally manipulate refresh, self-refresh, DLL state, pad VREF, and MC outstanding-request limits, so failure mid-sequence can leave `bad_state` set and the hardware unsafe; DT timing ordering must exactly match `emc_timing_registers[]`; `try_module_get(THIS_MODULE)` intentionally prevents unload, signaling teardown complexity.
- Study notes: the PRE/POST rate-change notifier flow is the core algorithm here; read `emc_prepare_timing_change()` in order, since it mirrors the hardware transition protocol step by step.

## `sources/bpf-next/drivers/memory/tegra/tegra30.c`
- Purpose: Tegra30 MC SoC description plus ICC-based latency-allowance tuning logic.
- Important symbols: `tegra30_mc_emem_regs[]` enumerates MC EMEM timing registers saved/used elsewhere; `tegra30_mc_clients[]` adds `fifo_size` metadata and LA/SMMU register mapping; `tegra30_mc_tune_client_latency()` converts requested bandwidth into per-client latency allowance ticks; `tegra30_mc_icc_set()` and `tegra30_mc_icc_aggreate()` wire that into the interconnect framework; `tegra30_mc_soc` exports the final descriptor.
- Dependencies: DT binding IDs, generic Tegra MC/SMMU code, Linux ICC framework, and register definitions from `mc.h`.
- Integration role: unlike newer Tegra SoCs that delegate to BPMP, Tegra30 computes latency allowance directly in-kernel from ICC bandwidth requests and writes LA registers per client.
- Risks: `client = &mc->soc->clients[src->id]` assumes ICC node IDs match array indexes, which is stronger than matching `.id`; the typo `tegra30_mc_icc_aggreate` is harmless but notable; FIFO-size-based tuning is heuristic and encoded from TRM guidance.
- Study notes: this file is the policy counterpart to `tegra30-emc.c`; MC-side arbitration tuning and EMC-side clock tuning are separate but coupled through shared rate/bandwidth assumptions.

## `sources/bpf-next/drivers/memory/ti-aemif.c`
- Purpose: TI asynchronous EMIF driver that programs per-chip-select bus timings and configuration from device tree, then instantiates child devices after setup.
- Important symbols: shift/mask macros encode/decode `A1CR` fields; `struct aemif_cs_data` stores per-CS timing/config; `aemif_check_cs_timings()` validates field ranges; `aemif_set_cs_timings()` updates timing bits; `of_aemif_parse_abus_config()` converts DT nanosecond values into register counts via `aemif_calc_rate()`.
- Dependencies: Linux clock, MMIO, OF/platform APIs, exported public header `linux/memory/ti-aemif.h`, and child population through `of_platform_populate()`.
- Integration role: serves as a parent timing/config controller for async devices attached under child DT nodes; it ensures timing registers are programmed before the child drivers probe.
- Risks: CS numbering depends on `cs_offset` for DA850 compatibility; `if (!of_property_read_u32(...)) if (val == 16)` has intentionally narrow bus-width handling and leaves other widths untouched; timing validation only checks timing fields, not `asize`/mode combinations.
- Study notes: this driver is mostly DT-to-register translation plus exported helper APIs for runtime timing changes by other kernel code.

## `sources/bpf-next/drivers/memory/ti-emif-pm.c`
- Purpose: TI EMIF power-management helper that allocates SRAM, copies suspend/resume EMIF code and data into it, and exposes function-table hooks for low-level PM paths.
- Important symbols: `struct ti_emif_data` holds SRAM physical/virtual mappings plus `pm_data` and `pm_functions`; `ti_emif_alloc_sram()` acquires separate SRAM pools for code and saved-register data; `ti_emif_push_sram()` copies the assembly blob plus PM data into executable SRAM; exported helpers `ti_emif_copy_pm_function_table()` and `ti_emif_get_mem_type()` let other PM code consume the setup.
- Dependencies: SRAM genalloc API, `linux/ti-emif-sram.h`, local `emif.h`, device-tree SRAM phandles, and the assembly blob symbols from `ti-emif-sram-pm.S`.
- Integration role: bridges normal kernel driver context and SRAM-resident PM code needed while DDR/EMIF state is unstable during suspend/resume.
- Risks: singleton `emif_instance` means only one active EMIF PM instance is supported; resume checks SRAM persistence by comparing the first word against `ti_emif_sram`, which is simple but fragile if SRAM contents coincidentally match; code/data SRAM allocation failure paths are manual.
- Study notes: the key abstraction is that suspend-time callers use virtual SRAM addresses, while resume-time callers use physical SRAM addresses because the MMU is off.

## `sources/bpf-next/drivers/memory/ti-emif-sram-pm.S`
- Purpose: SRAM-resident ARMv7 suspend/resume routines for TI EMIF, used when normal DDR-backed execution is unsafe.
- Important symbols: entry points `ti_emif_save_context`, `ti_emif_restore_context`, `ti_emif_run_hw_leveling`, `ti_emif_enter_sr`, `ti_emif_exit_sr`, `ti_emif_abort_sr`; blob symbols `ti_emif_pm_sram_data` and `ti_emif_sram_sz`; offsets come from `ti-emif-asm-offsets.h`.
- Dependencies: ARM assembly environment, `emif.h` register offsets/bit definitions, and the C-side copied `ti_emif_pm_data` layout.
- Integration role: performs raw EMIF register save/restore, self-refresh entry/exit, and DDR3 hardware leveling entirely from SRAM, with explicit virtual-vs-physical address usage depending on suspend or resume phase.
- Risks: ABI coupling to `ti_emif_pm_data` offsets is strict; loops waiting on EMIF ready bits have no timeout; AM43-specific register save/restore path is conditional on `EMIF_SRAM_AM43_REG_LAYOUT`, so mismatched config data would corrupt state handling.
- Study notes: this is binary-tooling-relevant code: symbol offsets and blob size are consumed by the C driver, so any assembly layout change affects runtime copying logic.

## `sources/bpf-next/drivers/memstick/Kconfig`
- Purpose: top-level Kconfig menu for the MemoryStick subsystem.
- Important symbols/configuration: `MEMSTICK` is the root tristate; `MEMSTICK_DEBUG` enables debug logging via `DEBUG`; submenus are delegated to `drivers/memstick/core/Kconfig` and `drivers/memstick/host/Kconfig`.
- Dependencies: standard Kconfig inclusion chain only.
- Integration role: gates build of both MemoryStick core and host drivers.
- Risks: none in code terms; feature visibility depends entirely on `MEMSTICK`.
- Study notes: debug support is centralized here and consumed in the Makefile via compiler flags.

## `sources/bpf-next/drivers/memstick/Makefile`
- Purpose: build wiring for the MemoryStick subsystem.
- Important symbols/configuration: `subdir-ccflags-$(CONFIG_MEMSTICK_DEBUG) := -DDEBUG` propagates debug logging to subdirectories; `obj-$(CONFIG_MEMSTICK)` pulls in `core/` and `host/`.
- Dependencies: Kbuild and `CONFIG_MEMSTICK[_DEBUG]`.
- Integration role: ensures subsystem-wide debug compilation and directory inclusion.
- Risks: debug flag is broad and affects every translation unit under `drivers/memstick/`.
- Study notes: very thin file; most behavior is in Kconfig and subdir Makefiles.

## `sources/bpf-next/drivers/memstick/core/Kconfig`
- Purpose: Kconfig options for MemoryStick core drivers.
- Important symbols/configuration: `MEMSTICK_UNSAFE_RESUME` opts into assuming cards persist across suspend; `MSPRO_BLOCK` and `MS_BLOCK` enable block-device drivers and imply `IOSCHED_BFQ`.
- Dependencies: `BLOCK` for both card drivers.
- Integration role: toggles core policy around resume safety and selects which card-type drivers are built on top of the memstick core bus.
- Risks: `MEMSTICK_UNSAFE_RESUME` explicitly risks data corruption; `MS_BLOCK` help text warns the driver is less tested and may damage cards.
- Study notes: this file defines user-visible operational risk more than implementation detail.

## `sources/bpf-next/drivers/memstick/core/Makefile`
- Purpose: build rules for the MemoryStick core directory.
- Important symbols/configuration: always builds `memstick.o` when `CONFIG_MEMSTICK`; conditionally adds `ms_block.o` and `mspro_block.o`.
- Dependencies: the Kconfig symbols from the same directory.
- Integration role: separates bus/core support from block-device protocol drivers.
- Risks: none.
- Study notes: confirms `memstick.c` is the mandatory substrate for all MemoryStick support.

## `sources/bpf-next/drivers/memstick/core/memstick.c`
- Purpose: MemoryStick core bus implementation, host/card lifecycle management, request orchestration, protocol bootstrap, sysfs exposure, and driver registration.
- Important symbols: global `cmd_retries` module parameter; `memstick_bus_type` and `memstick_host_class`; request helpers `memstick_init_req()` / `memstick_init_req_sg()`; host APIs `memstick_alloc_host()`, `memstick_add_host()`, `memstick_remove_host()`; protocol bootstrap handlers `h_memstick_set_rw_addr()` and `h_memstick_read_dev_id()`; media detection work item `memstick_check()`.
- Dependencies: Linux device model, workqueues, runtime PM, IDR, completions, and `linux/memstick.h` definitions for host/card/request structures and protocol constants.
- Integration role: host-controller drivers plug in by allocating a `memstick_host`, implementing callbacks like `request` and `set_param`, then adding the host. Card drivers register on the custom `memstick` bus and match on device ID fields read during enumeration.
- Risks: request retry logic in `memstick_next_req()` is subtle and mutates the previous request’s error/status in place; detection/rescan runs in a single global workqueue and uses timeouts for synchronous bootstrap; card probing temporarily swaps `host->card`, so state handling depends on careful locking in `memstick_check()`.
- Study notes: the bus model is minimal but nontrivial: enumeration is done by issuing protocol requests through the host callback path, then registering a `struct device` only after ID discovery. The suspend/resume story is host-centric, with optional unsafe resume controlled from Kconfig.
