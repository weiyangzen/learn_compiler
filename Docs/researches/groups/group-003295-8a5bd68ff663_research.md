## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra.c`
Purpose: core Tegra eFuse driver that bridges early boot fuse access, runtime platform-driver ownership, NVMEM exposure, and SoC identification.

Important symbols/configuration:
- Global singleton `static struct tegra_fuse *fuse` and exported `tegra_sku_info`.
- Match tables `tegra_fuse_match`, `tegra_fuse_acpi_match`, and legacy `car_match`.
- `tegra_fuse_probe()` hands early MMIO ownership to the real device, sets `fuse->soc`, registers the NVMEM provider, gets optional clock/reset, and performs a reset pulse.
- Early entrypoints `tegra_init_fuse()`, `tegra_fuse_read_early()`, `tegra_fuse_read_spare()`.
- Runtime/public API `tegra_fuse_readl()` and sysfs attribute groups `tegra_soc_attr_group` / `tegra194_soc_attr_group`.

Dependencies:
- SoC-specific descriptors from `fuse.h` (`struct tegra_fuse_soc`).
- Linux NVMEM, runtime PM, clocks, reset controller, OF/ACPI, SoC bus.
- APBMISC helpers such as `tegra_init_apbmisc()` and chip ID queries.

Integration role:
- Centralizes all fuse consumers behind NVMEM cells/lookups and exported read helpers.
- Populates `tegra_sku_info` during early boot so speedo/revision logic and regulator policy can use it later.
- Registers a SoC device with revision/platform strings for userspace.

Risks:
- Heavy reliance on a single global `fuse` object; not written for multiple instances.
- `tegra_fuse_read()` assumes 32-bit aligned reads (`bytes / 4`, stride 4).
- ACPI boot path only handles explicitly switched chip IDs in this file.
- Early-to-runtime remap handoff is delicate: probe restores/overrides `fuse->base` and finally `iounmap(base)`.

Study notes:
- Read this first when tracing any Tegra fuse access path.
- The main abstraction seam is `fuse->soc->init/probe/info/cells/lookups/keepouts`.

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra20.c`
Purpose: Tegra20-specific fuse backend, notable for using APBDMA for runtime reads.

Important symbols/configuration:
- `tegra20_fuse_read_early()` performs direct MMIO reads from `FUSE_BEGIN + offset`.
- `tegra20_fuse_read()` uses a DMA slave transfer into a coherent `u32` buffer, serialized by `fuse->apbdma.lock` and gated by runtime PM.
- `tegra20_fuse_probe()` allocates the DMA channel/buffer and installs cleanup actions.
- `tegra20_fuse_init()` sets `read_early`, initializes revision/speedo data, and seeds randomness from SKU/UID fuses.
- `tegra20_fuse_soc` binds init/probe/info and selects `tegra_soc_attr_group`.

Dependencies:
- DMAEngine APIs, runtime PM, Tegra APBDMA compatibility match, speedo init from `tegra20_init_speedo_data()`.

Integration role:
- Supplies the Tegra20 implementation behind the generic core driver.
- Adds boot randomness using fuse-derived identity/process fields.

Risks:
- `tegra20_fuse_read()` returns a `u32`, so PM/DMA configuration errors collapse into a numeric return value indistinguishable from a legitimate fuse value.
- DMA timeout only warns and terminates the channel; callers still get `0`.
- Probe intentionally returns `-EPROBE_DEFER` if APBDMA is unavailable.

Study notes:
- Tegra20 is the outlier; later chips use direct MMIO runtime reads instead of DMA.
- The coherent buffer lifecycle is entirely devm-action managed.

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse-tegra30.c`
Purpose: shared fuse backend/data table file for Tegra30 and many later Tegra generations.

Important symbols/configuration:
- Common accessors `tegra30_fuse_read_early()` and `tegra30_fuse_read()` implement direct 32-bit MMIO reads with runtime PM.
- `tegra30_fuse_init()` installs those readers, initializes revision, optionally runs `speedo_init`, and adds randomness from wafer/vendor/lot coordinates.
- Per-SoC `tegra_fuse_soc` instances define `info`, NVMEM cells, cell lookups, keepouts, sysfs attribute group, and `clk_suspend_on`.
- Later SoCs introduce `nvmem_keepout` ranges to hide reserved/sensitive fuse regions from the generic NVMEM window.

Dependencies:
- `fuse-tegra.c` for registration and lookup installation.
- NVMEM cell/lookup/keepout infrastructure.
- Optional speedo init functions for 30/114/124/210.

Integration role:
- Acts as the SoC catalog for fuse layout differences while reusing one read path.
- Connects fuse cells to downstream devices such as thermal sensor, XUSB padctl, SATA, and GPU.

Risks:
- Large compile-time surface via many `CONFIG_ARCH_TEGRA_*` blocks; behavior depends on build config as much as runtime compatible strings.
- Cell offsets and keepout windows are hardcoded; layout mistakes would silently expose wrong fuse words.
- `tegra30_fuse_read()` returns `0` on PM failure.

Study notes:
- This file is mostly data definitions after the common read/init helpers.
- `clk_suspend_on` matters to the generic suspend logic in `fuse-tegra.c`.

## `sources/bpf-next/drivers/soc/tegra/fuse/fuse.h`
Purpose: private header defining the fuse driver’s core data structures and cross-file interfaces.

Important symbols/configuration:
- `struct tegra_fuse_info`: low-level read function plus fuse space size/spare base.
- `struct tegra_fuse_soc`: per-SoC hooks and NVMEM metadata (`cells`, `lookups`, `keepouts`, sysfs group, `clk_suspend_on`).
- `struct tegra_fuse`: singleton runtime state, including MMIO base, clock/reset, early/runtime read hooks, SoC descriptor, and Tegra20 APBDMA fields.
- Declarations for APBMISC helpers, early fuse accessors, revision helpers, speedo init functions, and exported `tegra*_fuse_soc` objects.

Dependencies:
- Linux DMAEngine types, NVMEM structs, attribute groups, `struct tegra_sku_info` from public Tegra fuse headers.

Integration role:
- Defines the contract between the generic fuse core, SoC-specific fuse backends, and speedo logic.

Risks:
- The design assumes a single active `struct tegra_fuse`; no isolation for multiple controllers.
- `clk_suspend_on` is a subtle policy bit that affects system suspend behavior outside this header.

Study notes:
- This header is the quickest way to understand how the fuse subsystem is partitioned across files.

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra114.c`
Purpose: Tegra114 speedo/process classification from fused values and SKU/revision tables.

Important symbols/configuration:
- Threshold tables `soc_process_speedos` and `cpu_process_speedos`.
- `rev_sku_to_speedo_ids()` maps SKU to `cpu_speedo_id`, `soc_speedo_id`, and threshold index; A01 revision can downgrade CPU speedo ID based on extra fuse bits at `0x26c/0x270`.
- `tegra114_init_speedo_data()` reads speedo fuses, applies thresholds, and writes `cpu_process_id` / `soc_process_id`.

Dependencies:
- Early fuse reads via `tegra_fuse_read_early()`.
- Shared `tegra_sku_info`.

Integration role:
- Fills fields later used for logging, voltage policy, and SoC characterization.

Risks:
- Unknown SKU falls back to IDs/process threshold 0 with only an error log.
- Threshold tables are tiny and hardcoded; process binning is entirely table-driven.

Study notes:
- Tegra114 uses a simple two-corner classification compared with the more complex Tegra30/Tegra210 paths.

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra124.c`
Purpose: Tegra124/Tegra132 speedo and process-bin initialization for CPU/GPU/SoC.

Important symbols/configuration:
- FUSE register offsets for CPU/SOC/GPU speedos and IDDQ values.
- `rev_sku_to_speedo_ids()` assigns CPU/SOC/GPU speedo IDs and threshold index from SKU.
- `tegra124_init_speedo_data()` reads speedos, rejects an unfused CPU speedo value, computes per-domain process IDs from threshold tables, and stores debug-visible GPU data.

Dependencies:
- Early fuse access and `tegra_sku_info`.

Integration role:
- Produces `cpu_speedo_value`, `gpu_speedo_value`, `cpu_process_id`, `gpu_process_id`, `soc_process_id`, and IDDQ data for later platform policy.

Risks:
- Unknown SKU only logs and keeps default IDs.
- Early return on zero CPU speedo leaves process fields unset beyond whatever defaults existed.
- Several defined offsets (`FUSE_SOC_SPEEDO_1`, `FUSE_SOC_SPEEDO_2`, `FUSE_FT_REV`) are present but unused in this file.

Study notes:
- GPU speedo is explicitly sourced from `FUSE_CPU_SPEEDO_2`, which is easy to miss.

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra20.c`
Purpose: Tegra20 speedo extraction from spare fuse bits rather than simple 32-bit words.

Important symbols/configuration:
- Bit position macros for CPU/SOC speedo and redundant copies.
- `SPEEDO_ID_SELECT_*` macros choose the SoC speedo table from revision/SKU.
- `tegra20_init_speedo_data()` reconstructs speedo values bit-by-bit using `tegra_fuse_read_spare()`, multiplies by `SPEEDO_MULT`, and classifies CPU/SoC process corners.

Dependencies:
- Early spare-bit accessors and `tegra_sku_info`.

Integration role:
- Provides Tegra20-specific process IDs used by later policy code such as regulator coupling.

Risks:
- Redundant-bit OR logic assumes either main or redundant bit being set is sufficient.
- Process tables and selection logic are opaque and fixed; unknown combinations do not get explicit error handling beyond chosen defaults.

Study notes:
- This is the most bit-level speedo implementation in the subset.

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra210.c`
Purpose: Tegra210 speedo initialization with fuse-revision-dependent formulas.

Important symbols/configuration:
- `get_speedo_revision()` derives a 3-bit speedo revision from spare bits 2..4.
- `rev_sku_to_speedo_ids()` maps SKU/revision to CPU/GPU/SoC speedo IDs.
- `tegra210_init_speedo_data()` reads multiple speedo words, chooses one of three conversion paths depending on speedo revision, validates positive results, and classifies GPU/CPU/SoC process IDs via `get_process_id()`.

Dependencies:
- Early fuse access, spare-bit access, `tegra_sku_info`.

Integration role:
- Supplies both raw speedo values and process IDs for Tegra210 consumers.

Risks:
- `speedo_rev` parameter is accepted by `rev_sku_to_speedo_ids()` but not actually used inside the function.
- Unknown SKUs fall back to default IDs with logged errors.
- `get_process_id()` can return `-EINVAL`; callers store that directly into process ID fields.

Study notes:
- The conversion formulas for revision 2 and fallback values for older revisions are central to understanding Tegra210 binning.

## `sources/bpf-next/drivers/soc/tegra/fuse/speedo-tegra30.c`
Purpose: Tegra30 speedo/process-bin logic, including package-dependent SKU handling.

Important symbols/configuration:
- Large threshold enum/table set indexed by `threshold_index`.
- `fuse_speedo_calib()` decodes LP/G speedos from `FUSE_SPEEDO_CALIB_0` and optionally patches in low bits from spare fuses when ATE version >= 26.
- `rev_sku_to_speedo_ids()` uses revision, SKU, and package ID from `FUSE_PACKAGE_INFO` to choose CPU/SOC speedo IDs and threshold table.
- `tegra30_init_speedo_data()` computes speedo values and derives process IDs, with fallback correction when out of range.

Dependencies:
- Early fuse reads, spare-bit reads, `tegra_sku_info`.

Integration role:
- Feeds Tegra30 core voltage policy with CPU/SOC speedo IDs and process bins.

Risks:
- Global `threshold_index` is mutable file state during init.
- Process ID assignment uses `i - 1`, so boundary behavior depends on tables being sorted and having sentinel maxima.
- Unknown package/SKU/revision cases degrade to default IDs with warnings.

Study notes:
- Package ID materially changes binning for the same SKU; that is the main complexity here.

## `sources/bpf-next/drivers/soc/tegra/fuse/tegra-apbmisc.c`
Purpose: early APBMISC/strap register support used to derive chip ID, revision, platform, RAM code, and some Tegra194 error-masking control.

Important symbols/configuration:
- Global cached state: `apbmisc_base`, `long_ram_code`, `strapping`, `chipid`.
- Accessors `tegra_read_chipid()`, `tegra_get_chip_id()`, `tegra_get_major_rev()`, `tegra_get_minor_rev()`, `tegra_get_platform()`, `tegra_read_straps()`, `tegra_read_ram_code()`.
- `tegra_is_silicon()` treats pre-Tegra194 parts as always-silicon; later chips inspect platform bits.
- `tegra_init_revision()` maps chip minor revision to `tegra_sku_info.revision`, reads SKU fuse, and records platform.
- DT and ACPI init paths map APBMISC and strapping resources.

Dependencies:
- OF or ACPI resource discovery.
- Early fuse reads for SKU and A03 prime detection.

Integration role:
- Serves as the identity source used by fuse init, SoC registration, and platform-dependent policy.
- Exports `tegra194_miscreg_mask_serror()` to mask in-band errors on Tegra194.

Risks:
- Most accessors only warn if APBMISC state is unavailable; they still return cached zeros.
- `long_ram_code` depends on a DT property and changes RAM-code bitmask width.
- Pre-194 “always silicon” is an intentional simplification, not a generic detector.

Study notes:
- This file and `fuse-tegra.c` together establish all early Tegra identity state.

## `sources/bpf-next/drivers/soc/tegra/pmc.c`
Purpose: primary Tegra PMC driver covering early boot mapping, powergating, restart/poweroff hooks, IO pad power/voltage control, wake IRQ routing, pinctrl exposure, and PMC clock outputs across many SoCs.

Important symbols/configuration:
- Global singleton `static struct tegra_pmc *pmc`.
- Core abstractions: `struct tegra_pmc_soc`, `struct tegra_powergate`, `struct tegra_io_pad_soc`, `struct tegra_pmc_regs`, `struct tegra_wake_event`.
- Early init `tegra_pmc_early_init()` maps PMC registers, picks SoC data from `tegra_pmc_match`, detects TZ-only access on some SoCs, seeds available powergate bitmap, and sets interrupt polarity from DT.
- Probe path `tegra_pmc_probe()` replaces early mappings, parses DT suspend timings, installs reboot/sys-off handlers, initializes pinctrl/regmap/power domains/IRQ domain, then swaps `pmc->base` to the managed mapping.
- Public APIs include powergate control, IO pad power/voltage control, PMC lookup helpers, and suspend-mode helpers.

Dependencies:
- Clk, reset, OPP/regulator, genpd, pinctrl, syscore, regmap, irqdomain, sys-off, OF APIs, and public Tegra headers.
- Fuses indirectly matter via consumers such as voltage couplers, but this file itself uses PMC/DT state, not fuse tables, for most logic.

Integration role:
- Central hardware policy hub for Tegra SoCs.
- Exposes generic PM domains from DT `powergates` / `core-domain` children.
- Provides wake-event translation between PMC wake sources and Linux IRQs.
- Exposes IO pads as pinctrl groups with `PIN_CONFIG_POWER_SOURCE` and `PIN_CONFIG_MODE_LOW_POWER`.

Risks:
- Single global object and early-to-runtime remap handoff mirror the fuse driver’s singleton design.
- TrustZone-restricted parts depend on SMC read/write emulation; mixed direct vs secure access is subtle.
- Many SoC tables are hardcoded and compile-time selected; an incorrect table entry would affect power, wake, or pad control globally.
- Several helper paths degrade via warnings rather than hard failure, especially in wake IRQ processing and legacy DT fallbacks.
- The file mixes early init, runtime control, and large SoC data catalogs, so call-path tracing is nontrivial.

Study notes:
- For power domains, follow `tegra_powergate_add()` -> `tegra_powergate_power_up/down()`.
- For wake handling, focus on `tegra186_pmc_irq_set_*`, `tegra186_pmc_wake_syscore_*`, and IRQ domain allocation.
- For pad configuration, the key seam is `tegra_io_pad_*` plus pinconf wrappers.
- The lower half of the file is mostly SoC-specific static data.

## `sources/bpf-next/drivers/soc/tegra/regulators-tegra20.c`
Purpose: regulator coupler for Tegra20 that enforces cross-rail constraints among CORE, CPU, and RTC supplies.

Important symbols/configuration:
- `struct tegra_regulator_coupler` tracks attached regulators plus reboot/suspend mode flags and boot-derived minimum voltages.
- `tegra20_core_limit()` pins CORE minimum until PMC core-domain state is synced or reboot mode ends.
- `tegra20_core_rtc_update()` enforces visible constraints: CORE/RTC within `max_spread`, CPU at least ~120-125 mV below them, and suspend/reboot nominal adjustments.
- `tegra20_cpu_voltage_update()` sequences CPU and CORE/RTC changes safely depending on whether CPU voltage is rising or falling.
- Notifier hooks prepare safe voltages for suspend and soft reboot.

Dependencies:
- Regulator core coupler API, PM/reboot notifiers, `tegra_pmc_core_domain_state_synced()`, and fuse-derived `tegra_sku_info` for nominal voltage selection.

Integration role:
- Compensates for missing full runtime CORE DVFS integration by holding conservative minimum voltages until system PM state is trustworthy.
- Meant to attach automatically to DT-marked regulators on Tegra20 only.

Risks:
- Relies on DT annotations `nvidia,tegra-core-regulator`, `nvidia,tegra-rtc-regulator`, `nvidia,tegra-cpu-regulator`.
- Logs constraint violations but often continues trying to recover.
- Uses cached boot voltages as safety floors; if bootloader setup is poor, Linux inherits that policy.
- RTC voltage changes are forbidden directly; only CPU/CORE trigger balancing.

Study notes:
- This is policy code, not a regulator driver: it reacts to voltage changes elsewhere.
- The coupling behavior assumes `PM_SUSPEND_ON` balancing semantics.

## `sources/bpf-next/drivers/soc/tegra/regulators-tegra30.c`
Purpose: regulator coupler for Tegra30 enforcing CPU/CORE voltage relationships.

Important symbols/configuration:
- Similar `struct tegra_regulator_coupler` design, but only CORE and CPU rails are managed.
- `tegra30_core_limit()` delays deep CORE scaling until PMC core-domain state is synced.
- `tegra30_core_cpu_limit()` encodes minimum CORE voltage as a function of CPU voltage and some speedo IDs.
- `tegra30_voltage_update()` is the main balancing routine; it respects DT `max_spread` and `max_uV_step`, consumer constraints, reboot/suspend targets, and safe sequencing.
- Nominal voltage helpers use `tegra_sku_info.cpu_speedo_id` / `soc_speedo_id`.

Dependencies:
- Regulator coupler API, PM/reboot notifiers, PMC core-domain sync state, fuse speedo data.

Integration role:
- Provides safety rails for Tegra30 DVFS interactions before all CORE consumers are runtime-PM/OPP-synchronized.

Risks:
- Falls back to hardcoded defaults if DT omits `max_spread` or `max_uV_step`.
- Unknown or extreme voltage combinations return `-EINVAL`.
- Like the Tegra20 coupler, it assumes bootloader-provided voltages are initially sane enough to use as stored minima.

Study notes:
- The central logic is the iterative `cpu_target_uV` / `core_target_uV` stepping loop.
- Compared with Tegra20, the policy is simpler because there is no RTC rail coupling.

## `sources/bpf-next/drivers/soc/ti/Kconfig`
Purpose: Kconfig menu for TI SoC support under `drivers/soc/ti`.

Important symbols/configuration:
- Top-level `menuconfig SOC_TI`.
- Feature toggles for Keystone Navigator QMSS/DMA, AMx3 PM and wakeup M3 IPC, K3 Ring Accelerator, K3 SoC info, and PRUSS.
- `TI_SCI_INTA_MSI_DOMAIN` is defined outside the `SOC_TI` menu and silently selects `GENERIC_MSI_IRQ`.

Dependencies:
- Options are tightly gated by SoC families such as `ARCH_KEYSTONE`, `ARCH_K3`, `SOC_AM33XX`, `SOC_AM43XX`, and helper subsystems like `WKUP_M3_RPROC`, `TI_SCI_INTA_IRQCHIP`, `SOC_BUS`, `MFD_SYSCON`.

Integration role:
- Drives which TI SoC driver objects get built in the adjacent Makefile.

Risks:
- Build availability depends on architecture symbols; some options also allow `COMPILE_TEST`, so compile coverage can exceed runtime relevance.
- Help text has a small typo in `KEYSTONE_NAVIGATOR_DMA` (“Say y tp”).

Study notes:
- This file is pure configuration metadata; there is no runtime behavior here.

## `sources/bpf-next/drivers/soc/ti/Makefile`
Purpose: build manifest for TI SoC drivers.

Important symbols/configuration:
- Maps Kconfig symbols to objects: `knav_qmss.o`, `knav_dma.o`, `pm33xx.o`, `wkup_m3_ipc.o`, `ti_sci_inta_msi.o`, `k3-ringacc.o`, `k3-socinfo.o`, `pruss.o`, `smartreflex.o`.
- `knav_qmss.o` is a composite object from `knav_qmss_queue.o` and `knav_qmss_acc.o`.

Dependencies:
- Directly consumes Kconfig symbols from `drivers/soc/ti/Kconfig` and elsewhere, such as `CONFIG_POWER_AVS_OMAP`.

Integration role:
- Encodes the build-time composition of TI SoC support within this directory.

Risks:
- None in runtime logic here; the main study value is tracing which config symbol pulls in which object.
- `smartreflex.o` is controlled by a config symbol not declared in the provided TI Kconfig subset.

Study notes:
- Use this file alongside `Kconfig` to map user-visible config choices to actual compilation units.
