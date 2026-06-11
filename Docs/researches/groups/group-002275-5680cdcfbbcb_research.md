## `sources/bpf-next/drivers/memory/renesas-rpc-if.c`
Purpose: core platform driver for Renesas RPC-IF / xSPI memory interfaces. It abstracts two hardware backends behind `rpcif_impl`, exposes shared helper APIs (`rpcif_sw_init`, `rpcif_hw_init`, `rpcif_prepare`, `rpcif_manual_xfer`, `rpcif_dirmap_read`, `xspi_dirmap_write`), and spawns a child platform device for either SPI NOR or HyperFlash based on the DT flash child.

Important symbols/configuration:
- `struct rpcif_priv` is the full controller state: mapped regs, direct-map window, clocks/resets, transfer staging fields, protocol metadata.
- `struct rpcif_impl` is the key polymorphic layer; RPCIF and XSPI variants plug different `hw_init`, `prepare`, `manual_xfer`, `dirmap_read`, and completion status registers.
- Custom regmap accessors (`rpcif_reg_read`/`write`) enforce width-sensitive access to `SMRDR/SMWDR` based on `xfer_size`; this is essential for 1/2/4/8-byte transactions.
- `rpcif_prepare_impl` and `xspi_prepare_impl` translate a generic `rpcif_op` into hardware register fields and protocol mode selections (`PROTO_*` for xSPI).

Dependencies/integration:
- Depends on DT match data for SoC-specific `rpcif_info`, `regmap`, resets, clocks, and register definitions from `renesas-rpc-if-regs.h` / `renesas-xspi-if-regs.h`.
- Integrates with runtime PM and child memory drivers via exported symbols rather than performing flash protocol logic itself.

Risks:
- Error recovery is stateful: failed manual transfers hard-reset hardware and re-run init, so callers depend on correct `bus_size` and init state reconstruction.
- Direct-map reads have hardware-specific workarounds; RPCIF falls back to dirmap for address-less reads due to corrupted manual-mode data.
- Pointer arithmetic on `void *buffer` relies on kernel/GNU C extensions.
- Probe assumes first DT child determines flash type; malformed DT can suppress child-device creation.

Study notes:
- Read this as two drivers sharing one front-end API.
- The most important control flow is `prepare()` -> `manual_xfer()` / `dirmap_read()`.
- Compare timeout/completion handling: RPCIF polls `RPCIF_CMNSR_TEND`, XSPI polls `XSPI_INTS_CMDCMP`.

## `sources/bpf-next/drivers/memory/renesas-xspi-if-regs.h`
Purpose: register and bitfield definitions for the Renesas RZ xSPI block used by the xSPI path in `renesas-rpc-if.c`.

Important symbols/configuration:
- Register offsets for wrapper, bridge-map, command-map, manual command buffers, calibration, and interrupt registers (`XSPI_WRAPCFG`, `XSPI_CMCFG*`, `XSPI_CDTBUF0`, `XSPI_CDD*BUF0`, `XSPI_INTS/INTC/INTE`).
- Encoders for command/address/data sizes and protocol selection (`XSPI_CDTBUF_*`, `XSPI_LIOCFG_PRTMD`).
- `MWRSIZE_MAX` caps bridge-map writes at 64 bytes.
- `PROTO_1S_2S_2S`, `PROTO_2S_2S_2S`, `PROTO_1S_4S_4S`, `PROTO_4S_4S_4S` are the protocol mode constants computed by `xspi_prepare_impl`.

Dependencies/integration:
- Pure header, consumed by the core driver. No standalone logic.
- Assumes Linux `BIT()`/mask conventions from `<linux/bits.h>`.

Risks:
- Macro naming mixes full-command and upper-byte forms (`RDCMD`, `RDCMD_UPPER_BYTE`, `WRCMD_UPPER`); callers must choose the right packing.
- Width comments and masks are hardware-specific; incorrect reuse on another IP revision would silently misprogram the controller.

Study notes:
- Keep this header beside `xspi_manual_xfer_impl` and `xspi_dirmap_*`; nearly every write there is a direct application of these macros.
- `XSPI_CDTBUF_CMD_FIELD()` only inserts an 8-bit command into the upper byte of a 16-bit command field, matching the driver’s optional opcode concatenation behavior.

## `sources/bpf-next/drivers/memory/samsung/Kconfig`
Purpose: Kconfig entry point for Samsung memory-controller-related drivers.

Important symbols/configuration:
- `SAMSUNG_MC` gates the subtree.
- `EXYNOS5422_DMC` builds the Exynos5422 dynamic memory controller DVFS driver; depends on devfreq/devfreq-event infrastructure and selects `DDR`.
- `EXYNOS_SROM` builds the SROM controller driver; mainly suspend/resume unless DT child configuration is supplied.

Dependencies/integration:
- `EXYNOS5422_DMC` depends on `DEVFREQ_GOV_SIMPLE_ONDEMAND`, `PM_DEVFREQ`, and `PM_DEVFREQ_EVENT`.
- `EXYNOS_SROM` is broader: either native Exynos ARM build or COMPILE_TEST with I/O memory.

Risks:
- Driver availability is strongly DT- and framework-dependent; enabling config without matching bindings or PM/devfreq support will not yield useful runtime behavior.

Study notes:
- This file explains the split: one driver is DVFS-heavy (`exynos5422-dmc.c`), the other is simpler bus/register configuration (`exynos-srom.c`).

## `sources/bpf-next/drivers/memory/samsung/Makefile`
Purpose: build wiring for Samsung memory drivers.

Important symbols/configuration:
- `obj-$(CONFIG_EXYNOS5422_DMC) += exynos5422-dmc.o`
- `obj-$(CONFIG_EXYNOS_SROM) += exynos-srom.o`

Dependencies/integration:
- Directly mirrors `Kconfig`; no composite objects or per-SoC split.

Risks:
- None in logic; purely build selection.

Study notes:
- Confirms there are only two compiled translation units in this subtree.

## `sources/bpf-next/drivers/memory/samsung/exynos-srom.c`
Purpose: platform driver for Exynos SROM controller. It configures external memory banks from DT child nodes and preserves controller state across suspend/resume.

Important symbols/configuration:
- `struct exynos_srom` holds the MMIO base plus a register snapshot buffer.
- `exynos_srom_configure_bank()` parses child-node properties: `reg`, `reg-io-width`, `samsung,srom-page-mode`, `samsung,srom-timing`.
- Bank configuration writes packed bitfields into `EXYNOS_SROM_BW` and per-bank `BCx` timing registers.
- `exynos_srom_save()` / `restore()` snapshot a small fixed register set listed in `exynos_srom_offsets`.

Dependencies/integration:
- Depends on DT child nodes describing external devices/banks; after successful configuration it calls `of_platform_populate()` to instantiate them.
- Uses `exynos-srom.h` for all field positions.

Risks:
- `bank *= 4` assumes `reg` is a chip-select index fitting the packed BW layout; malformed DT values are only partly validated.
- If any child bank parse fails, the driver still stays resident for suspend/resume but suppresses child probing; this can hide partial configuration problems.
- Register dump allocation uses `kzalloc_objs`, so this code expects newer kernel allocation helpers.

Study notes:
- The driver is intentionally narrow: configure static memory timing once, then mostly act as a state-preserver.
- Suspend/resume behavior matters as much as initial probe because SROM register contents are not assumed persistent.

## `sources/bpf-next/drivers/memory/samsung/exynos-srom.h`
Purpose: register offsets and bitfield shifts for Exynos SROMC.

Important symbols/configuration:
- Offsets for `BW` and `BC0..BC5`.
- Packed per-chip-select field layout in `EXYNOS_SROM_BW`.
- Timing field shifts for `BCx`: `PMC`, `TACP`, `TCAH`, `TCOH`, `TACC`, `TCOS`, `TACS`.

Dependencies/integration:
- Consumed by `exynos-srom.c`; there is no logic here.

Risks:
- The comment says BW holds 4 x 4-bit settings for NCS0-NCS3, but defines shifts up to NCS5; readers need to trust SoC-specific context rather than the comment alone.
- No masks for `BCx` fields; caller must supply properly ranged values.

Study notes:
- This header is minimal but enough to decode `exynos_srom_configure_bank()` writes.

## `sources/bpf-next/drivers/memory/samsung/exynos5422-dmc.c`
Purpose: devfreq-based DVFS driver for the Exynos5422 dynamic memory controller. It manages DMC clocks, regulator voltage, DRAM timing tables, and utilization feedback from counters/IRQs.

Important symbols/configuration:
- `struct exynos5_dmc` is the central runtime object: OPP table, timing arrays, DRAM timing metadata, regulators/clocks, performance counters, and governor state.
- Frequency changes go through `exynos5_dmc_target()` -> `exynos5_dmc_change_freq_and_volt()`, which performs a safe transition via a bypass clock, alternate timing bank, PLL retuning, then voltage re-alignment.
- `create_timings_aligned()` computes register values from LPDDR3 timing specs and minimum tCK constraints parsed from DT via `of_lpddr3_get_ddr_timings()` / `of_lpddr3_get_min_tck()`.
- Two utilization modes exist: polling via devfreq-event counters, or IRQ mode using DREX overflow interrupts and a coarse load heuristic. Module param `irqmode` selects IRQ mode when IRQs are present.

Dependencies/integration:
- Heavy dependencies on devfreq, OPP, regulators, common clock framework, syscon regmap, and DT DDR timing helpers from sibling headers.
- Uses `DEVFREQ_GOV_SIMPLE_ONDEMAND`; thresholds differ between IRQ and polling modes.
- Requires DT phandles for clock syscon, memory timing data, regulators, and optional devfreq-event devices.

Risks:
- Clock enable/set-parent calls in the transition path are not uniformly checked for failure; some `clk_prepare_enable()`/`clk_set_rate()` calls ignore return codes.
- Timing arrays are allocated with `TIMING_COUNT` elements, but indexed by `opp_count`; correctness depends on OPP count not exceeding that macro.
- `of_get_dram_timings()` overwrites `ret` in a loop and doesn’t break on per-OPP failure, so only the last calculation status is returned.
- IRQ-mode load estimation is deliberately approximate, not counter-accurate.

Study notes:
- The core of the driver is not governor glue but the safe memory-frequency transition sequence.
- Read timing-bank switching (`TIMINGROW0/1`, `TIMINGDATA0/1`, `TIMINGPOWER0/1`) together with bypass-clock selection to understand why two timing register sets exist.

## `sources/bpf-next/drivers/memory/stm32-fmc2-ebi.c`
Purpose: configurable STM32 FMC2 external bus interface driver for SRAM/PSRAM/NOR chip-selects. It parses child DT nodes, validates requested bus mode/timings, programs per-CS FMC2 registers, instantiates child devices, and preserves state across PM transitions.

Important symbols/configuration:
- `struct stm32_fmc2_ebi` stores controller state plus saved `BCR/BTR/BWTR` setups, shared registers, bank ownership, semaphore/CID state, and whether privileged access to CFGR is allowed.
- `struct stm32_fmc2_prop` describes one DT property end-to-end: name, validation callback, ns-to-cycles conversion, and register application logic.
- Two property tables exist: generic MP1 and MP25-specific, reflecting different placement of common-clock settings and low-pulse configuration.
- `stm32_fmc2_ebi_set_trans_type()` is the main mode encoder; it maps enumerated transaction types to BCR/BTR/BWTR bitfields.

Dependencies/integration:
- Uses regmap-on-syscon/device-node, runtime PM, optional reset, DT child enumeration, and `of_platform_populate()` for downstream devices.
- MP25 adds resource isolation/firewall checks via `FMC2_SECCFGR`, `CIDCFGR`, and semaphores in `SEMCR`.

Risks:
- Property parsing skips invalid-in-context properties by returning success when `check()` fails; that is forgiving but can hide DT mistakes.
- Access control on MP25 is subtle: some configuration is allowed only when `access_granted`, while bank-local programming may still proceed.
- Timing conversion functions return `u32` but use `regmap_read()` error paths; negative errors collapse into large unsigned values if misused.
- Bank assignment includes `FMC2_NAND`; `nwait` sharing rules can reject mixed topologies late in parse.

Study notes:
- This file is essentially a DT-property interpreter plus register policy engine.
- For understanding behavior, follow `probe()` -> `parse_dt()` -> `setup_cs()` -> per-property callbacks.

## `sources/bpf-next/drivers/memory/stm32_omm.c`
Purpose: STM32MP25 Octo Memory Manager driver. It coordinates two OSPI child instances, programs OMM mux/CS override behavior, validates/sets AMCR memory-map partitioning, and populates child devices.

Important symbols/configuration:
- `struct stm32_omm` holds OMM register base, memory-map resource, bulk clocks, child resets, saved control register, and a `restore_omm` flag for resume.
- `stm32_omm_set_amcr()` cross-checks DT `memory-region` entries against the OMM memory-map aperture and a syscfg AMCR field; it can program or only verify the AMCR split.
- `stm32_omm_configure()` disables child OSPIs first, gathers child clock rates, resets the OMM block, then applies optional DT properties `st,omm-mux`, `st,omm-req2ack-ns`, and `st,omm-cssel-ovr`.
- Firewall/resource access is checked for the OMM itself and each child via `stm32_firewall_*`.

Dependencies/integration:
- Depends on runtime PM, bulk clocks (`omm`, `ospi1`, `ospi2`), exclusive child resets, syscfg regmap phandle args (`st,syscfg-amcr`), child platform population, and STM32 firewall APIs.
- Child count is fixed at exactly two.

Risks:
- `stm32_omm_set_amcr()`’s `res1` overlap check relies on prior loop state and only compares the second region against the first; the code assumes exactly two children.
- When muxing is enabled, child clocks must stay enabled persistently; suspend/resume and remove must mirror that correctly.
- Access-denied mode still verifies AMCR coherence but cannot fix it, so broken firmware/syscfg state becomes fatal.

Study notes:
- This driver is more of a topology/orchestration layer than a memory protocol driver.
- The key model is: validate memory-map partitioning, possibly rewire OMM, then create two OSPI children.

## `sources/bpf-next/drivers/memory/tegra/Kconfig`
Purpose: Kconfig definitions for NVIDIA Tegra memory controller and EMC drivers.

Important symbols/configuration:
- `TEGRA_MC` enables the generic Tegra memory controller core and selects `INTERCONNECT`.
- Per-SoC EMC drivers: `TEGRA20_EMC`, `TEGRA30_EMC`, `TEGRA124_EMC`, `TEGRA210_EMC`.
- `TEGRA210_EMC_TABLE` is an internal bool used to build the timing table object.

Dependencies/integration:
- SoC-specific defaults track `ARCH_TEGRA_*`.
- Older EMC drivers select devfreq/DDR or PM_OPP as needed.

Risks:
- EMC and MC are separate build units; enabling only one side may leave some bandwidth/timing functionality unavailable depending on platform.

Study notes:
- This file shows the architectural split: `mc.c` is the common controller core, while EMC drivers are separate frequency/timing managers.

## `sources/bpf-next/drivers/memory/tegra/Makefile`
Purpose: build composition for Tegra MC and EMC sources.

Important symbols/configuration:
- `tegra-mc-y := mc.o` plus SoC fragments (`tegra20.o`, `tegra30.o`, `tegra114.o`, `tegra124.o`, `tegra186.o`, `tegra194.o`, `tegra234.o`, `tegra264.o`) based on `CONFIG_ARCH_TEGRA_*`.
- EMC objects are compiled separately (`tegra20-emc.o`, `tegra30-emc.o`, `tegra124-emc.o`, `tegra210-emc.o`, `tegra186-emc.o`).
- `tegra210-emc-y` is a composite object from core plus configuration data.

Dependencies/integration:
- Mirrors Kconfig and makes the MC core a shared object with SoC-specific data/ops linked in.

Risks:
- Same source file reused across SoCs (`tegra124.o` for Tegra132, `tegra186.o` for newer SoCs) means SoC match tables and data structures do most of the specialization.

Study notes:
- Useful for locating where “generic” behavior stops and SoC tables begin.

## `sources/bpf-next/drivers/memory/tegra/mc.c`
Purpose: common Tegra memory-controller driver. It provides DT match/probe flow, reset-controller registration, IRQ/error handling, timing-table loading for older SoCs, interconnect provider setup, and exported APIs for other Tegra drivers.

Important symbols/configuration:
- `devm_tegra_memory_controller_get()` is the main consumer-facing acquisition API.
- Reset handling is abstracted via `tegra_mc_reset_ops_common` and wrapped into Linux reset-controller ops (`tegra_mc_hotreset_*`).
- `tegra30_mc_handle_irq()` decodes MC fault interrupts, maps client IDs to names, reconstructs fault addresses, and logs direction/security/type.
- `tegra_mc_interconnect_setup()` registers an ICC provider where each MC client becomes a node feeding the MC aggregate node, which links to EMC.
- For Tegra30-era SoCs, `tegra30_mc_probe()` sets latency allowance defaults and loads EMEM timing tables keyed by RAM code.

Dependencies/integration:
- Depends on SoC descriptors (`tegra_mc_soc`) from per-SoC files, optional SMMU integration, common clock, debugfs, ICC, reset framework, and DT child timing tables.
- `tegra_mc_write_emem_configuration()` is used by EMC drivers during frequency transitions.

Risks:
- Error decoding is SoC-data-driven; missing masks or register offsets in `tegra_mc_soc` will produce misleading fault logs.
- Some subsystems are best-effort: ICC or SMMU setup failures log errors but do not abort probe.
- `tegra_mc_num_channel_enabled()` treats nonpositive channel-enable register values as “all channels enabled”; that fallback is intentionally loose.

Study notes:
- The core pattern is “table-driven SoC behavior”: the file is mostly infrastructure plus hooks into `mc->soc`.
- Pay attention to exported helpers; other Tegra drivers depend on them more than on MC internals.

## `sources/bpf-next/drivers/memory/tegra/mc.h`
Purpose: common MC register definitions, inline accessors, exported declarations, and internal helper constants for the Tegra memory-controller subsystem.

Important symbols/configuration:
- Register offsets and interrupt/status bit definitions used by `mc.c` and SoC files.
- Inline accessors `mc_readl/writel` and channel-aware `mc_ch_readl/writel`.
- ICC internal node IDs: `TEGRA_ICC_MC`, `TEGRA_ICC_EMC`, `TEGRA_ICC_EMEM`.
- Extern declarations for per-SoC `tegra_mc_soc` descriptors and ops tables.

Dependencies/integration:
- Bridges Linux basics (`bits.h`, `io.h`) with public Tegra MC types from `<soc/tegra/mc.h>`.
- Used by both MC core and EMC/SoC-specific sources.

Risks:
- Some helper accessors silently return/do nothing if channel register bases are absent; callers must know whether channelized MC access is valid.
- High-address error decoding has multiple SoC-specific schemes encoded by masks/shifts; misuse gives wrong fault addresses.

Study notes:
- This header is the shared vocabulary for the Tegra memory stack.
- Reading it first makes the SoC tables in `tegra114.c` and transition logic in `tegra124-emc.c` easier to parse.

## `sources/bpf-next/drivers/memory/tegra/tegra114.c`
Purpose: Tegra114 SoC descriptor file for the MC/SMMU stack. It is primarily static data: client tables, SWGROUP routing, reset lines, interrupt masks, and the final `tegra114_mc_soc` descriptor.

Important symbols/configuration:
- `tegra114_mc_clients[]` maps memory-client IDs to names, SMMU bits, SWGROUPs, and latency-allowance registers/defaults.
- `tegra114_swgroups[]` and `tegra114_groups[]` define SMMU groupings, including a `drm` aggregation.
- `tegra114_mc_resets[]` describes hot-reset control/status bits for clients.
- `tegra114_mc_soc` binds everything together: address width, atom size, interrupt masks, reset ops, shared `tegra30_mc_ops`, and generic error register layout.

Dependencies/integration:
- Consumed by `mc.c` through the DT match table and SoC hook system.
- Relies on public DT bindings for reset IDs and SWGROUP enums.

Risks:
- Almost all behavior is data-driven here; any bad client ID, LA default, or SMMU register bit quietly misroutes bandwidth/QoS or access control.
- No runtime validation ensures client tables match hardware.

Study notes:
- Treat this as a hardware description table, not procedural logic.
- The repeated `.regs.la` and `.regs.smmu` entries are the important payload.

## `sources/bpf-next/drivers/memory/tegra/tegra124-emc.c`
Purpose: Tegra124/Tegra132 external memory controller driver. It owns DRAM timing tables, safe clock/timing transition sequencing, OPP integration, debugfs rate control, and EMC-side ICC bandwidth enforcement.

Important symbols/configuration:
- `struct tegra_emc` holds EMC registers, MC handle, DRAM type/width/device count, current/available timings, debugfs state, ICC provider, and aggregated rate requests.
- `struct emc_timing` is the per-rate timing payload loaded from DT; it includes a large burst-register array plus mode/ZCAL/autocal fields.
- Transition sequencing is split between callback-style `tegra124_emc_prepare_timing_change()` and `tegra124_emc_complete_timing_change()`, registered through `tegra124_clk_set_emc_callbacks()`.
- `emc_request_rate()` arbitrates multiple min/max request sources, currently debugfs and ICC, and applies the result through `dev_pm_opp_set_rate()`.

Dependencies/integration:
- Strong integration with Tegra MC (`devm_tegra_memory_controller_get()`, `tegra_mc_write_emem_configuration()`), Tegra clock callbacks, DT timing tables keyed by RAM code, OPP framework, ICC, and optional debugfs.
- Probe reads DRAM type and bus width from live EMC registers, then aligns DT timing tables to the current hardware state.

Risks:
- Timing change code is hardware-sequence-sensitive; ordering mistakes would destabilize DRAM.
- Driver intentionally pins its module with `try_module_get(THIS_MODULE)` and does not implement unload complexity.
- DT timing data is mandatory for full DVFS; without a RAM-code-matching node the driver still probes, but rate flexibility may be limited to current state plus OPP behavior.
- Some sequences log timeout errors but continue unless the surrounding path checks them.

Study notes:
- This is the most sequence-heavy file in the set; read it as a state machine for DRAM-safe clock switching.
- The major conceptual split is: DT timing ingestion, transition callbacks, and policy layers (OPP/debugfs/ICC).
