## `sources/bpf-next/drivers/edac/Kconfig`
- Purpose: top-level EDAC feature matrix. It defines the core `EDAC` subsystem gate plus per-platform/per-controller drivers, optional subsystem features, and a few helper booleans.
- Important configuration: `EDAC` depends on `HAS_IOMEM && EDAC_SUPPORT && RAS`; optional core features are `EDAC_DEBUG`, `EDAC_SCRUB`, `EDAC_ECS`, and `EDAC_MEM_REPAIR`. `EDAC_GHES` explicitly routes firmware-first GHES/APEI errors through EDAC and warns about racing hardware-native handlers.
- Integration role: every driver in this directory is enabled from here, with platform guards such as `PCI`, `X86_MCE_INTEL`, `ARM64`, `ARCH_*`, `ACPI`, `PCI_MMCONFIG`, and `COMPILE_TEST`.
- Risks: several options encode non-obvious build/runtime constraints, e.g. `EDAC_SKX/I10NM/IMH` vs `ACPI_NFIT`, `EDAC_MPC85XX` and `EDAC_ALTERA` forcing built-in-only `EDAC=y`, and GHES disabling hardware-driven mechanisms when firmware-first is active.
- Study notes: `EDAC_DECODE_MCE` is effectively an AMD-specific companion; Altera is split into a parent enable plus per-IP child options; newer feature flags (`SCRUB`, `ECS`, `MEM_REPAIR`) imply shared sysfs interfaces in the core.

## `sources/bpf-next/drivers/edac/Makefile`
- Purpose: build map for EDAC core objects and all hardware-specific drivers.
- Important symbols: `obj-$(CONFIG_EDAC) := edac_core.o` assembles the common framework from `edac_mc.o`, `edac_device.o`, sysfs helpers, module glue, and optional `debugfs.o`, `scrub.o`, `ecs.o`, `mem_repair.o`.
- Dependencies/integration: config symbols from Kconfig directly select objects; `CONFIG_PCI` conditionally extends the core with `edac_pci.o` and `edac_pci_sysfs.o`. Shared implementation is reused through multi-object modules like `mpc85xx_edac_mod`, `layerscape_edac_mod`, and `skx_edac_common.o`.
- Risks: object composition is part of behavior. For example `EDAC_SKX`, `EDAC_I10NM`, and `EDAC_IMH` all share `skx_common.o`; changing that file affects multiple families. `edac_op_state` behavior also depends on which drivers compile in poll vs IRQ support.
- Study notes: `a72_edac.o`, `al_mc_edac.o`, `altera_edac.o`, `amd64_edac.o`, and `amd76x_edac.o` are all independent leaf drivers hanging off the same core APIs.

## `sources/bpf-next/drivers/edac/a72_edac.c`
- Purpose: ARM Cortex-A72 cache/TLB EDAC device driver. It polls per-CPU syndrome registers for L1 I-cache, L1 D-cache, TLB, and L2 errors and reports them through the EDAC device API.
- Important symbols: `SYS_CPUMERRSR_EL1` and `SYS_L2MERRSR_EL1` are the architectural syndrome registers; `report_errors()` decodes `RAMID` and fatality bits; `a72_edac_check()` walks online CPUs filtered by `compat_mask`.
- Dependencies: uses OF CPU nodes (`of_cpu_device_node_get`, `of_match_node`, `edac-enabled` property), SMP cross-calls (`smp_call_function_single`), and EDAC device helpers (`edac_device_alloc_ctl_info`, `edac_device_handle_ce/ue`).
- Integration role: the module self-discovers compatible CPUs at init time, registers a synthetic `platform_device`, then binds a `platform_driver` to expose one EDAC device with two logical blocks per CPU (`L`, count 2).
- Risks: the driver only activates when CPU DT nodes are both compatible and carry `edac-enabled`; no ACPI path is visible. `mesr` is stack-shared across cross-calls but used synchronously (`wait=true`), so behavior depends on that invariant. If no compatible CPUs are found, init silently returns success without registering anything.
- Study notes: the driver clears syndrome registers immediately after reading valid entries, so it acts as both reporter and consumer of pending error state.

## `sources/bpf-next/drivers/edac/al_mc_edac.c`
- Purpose: EDAC memory-controller driver for Amazon Annapurna Labs MC hardware, handling correctable and uncorrectable ECC events from MMIO registers.
- Important symbols: register layout is defined by `AL_MC_ECC_*` offsets and `FIELD_GET` masks; `handle_ce()` and `handle_ue()` read count/address/syndrome registers, clear hardware status, format a message, and call `edac_mc_handle_error()`.
- Dependencies: platform MMIO via `devm_platform_ioremap_resource`, DT IRQ lookup by name (`"ue"`, `"ce"`), EDAC MC allocation (`edac_mc_alloc`, `edac_mc_add_mc`), and scrub reporting via `get_scrub_mode()`.
- Integration role: supports mixed interrupt/polling operation. If either IRQ is missing, it sets global `edac_op_state = EDAC_OPSTATE_POLL` and installs `mci->edac_check`; otherwise it runs interrupt-driven.
- Risks: `edac_op_state` is global EDAC state, so partial-IRQ fallback affects how this driver presents itself. Error localization is message-only: `edac_mc_handle_error()` is invoked with page/channel/topology coordinates zeroed or `-1`, so higher-level consumers get limited physical placement.
- Study notes: the driver models a single chip-select layer of size 1 and initializes only the first `dimm_info`, which reflects a coarse-grained controller view rather than full DIMM topology.

## `sources/bpf-next/drivers/edac/altera_edac.c`
- Purpose: large multi-role EDAC implementation for Altera/Intel SoCFPGA ECC blocks. It includes SDRAM-controller support, generic EDAC-device support for peripheral memories, and Arria10/Stratix10 ECC-manager plumbing.
- Important symbols/configuration: compile-time partitioning is heavy: `CONFIG_EDAC_ALTERA_SDRAM`, `OCRAM`, `L2C`, `ETHERNET`, `NAND`, `DMA`, `USB`, `QSPI`, `SDMMC`. Key private tables are `struct altr_sdram_prv_data` and `struct edac_device_prv_data`, which parameterize per-IP offsets, masks, setup hooks, injection ops, and IRQ handlers.
- Dependencies: deep DT/syscon/regmap integration, chained IRQ domains for Arria10 ECC manager, optional SMC calls for Stratix10 SDRAM ECC status/reporting, debugfs injection hooks under `CONFIG_EDAC_DEBUG`, genalloc-backed OCRAM testing, and EDAC MC/device core APIs.
- Integration role: three layers are visible. `altr_edac_driver` populates child OF devices from an ECC-manager node; `altr_sdram_edac_driver` exposes SDRAM through the EDAC MC framework; `altr_edac_device_driver` and `altr_edac_a10_driver` expose peripheral ECC blocks through the EDAC device framework, with Arria10/Stratix10 centralizing shared IRQ routing.
- Risks: error policy is aggressive for several paths: SDRAM UE and some device UEs call `panic()`, suspend is denied when SDRAM EDAC is enabled, and debugfs injection deliberately corrupts live memory/cache state. Resource/control flow is complex, especially around devres groups, secondary Port B SDMMC device creation, and 32-bit vs 64-bit IRQ handling differences.
- Study notes: this file is table-driven but not uniform. Legacy Cyclone/Arria5, Arria10, and Stratix10 paths differ materially in initialization, IRQ topology, and injection behavior, so read it as several related drivers sharing helpers rather than a single flat implementation.

## `sources/bpf-next/drivers/edac/altera_edac.h`
- Purpose: shared ABI-like header for `altera_edac.c`, defining register offsets, bit masks, hardware helper structs, and per-device private-data contracts.
- Important symbols: it encodes multiple hardware families in one place: Cyclone V SDRAM, Arria10 SDRAM/ECC manager/L2/OCRAM/common blocks, and Stratix10 ECC blocks. Core data contracts are `altr_sdram_prv_data`, `edac_device_prv_data`, `altr_edac_device_dev`, and `altr_arria10_edac`.
- Dependencies/integration: the `.c` file relies on these constants for raw MMIO/regmap programming and on the function-pointer fields for setup, memory allocation, IRQ handling, and debugfs injection file operations.
- Risks: this header is effectively the hardware contract. Incorrect masks or offsets would break status clearing, injection, or ECC enable checks across many subdrivers. It also mixes legacy and newer SoC generations, increasing the chance of accidental cross-family misuse.
- Study notes: `edac_device_prv_data` is the key abstraction to track; it explains why the `.c` file can share generic probe/handler logic across many ECC-protected peripheral memories.

## `sources/bpf-next/drivers/edac/amd64_edac.c`
- Purpose: main EDAC driver for AMD/Hygon memory controllers across multiple generations, from K8 DCT-based controllers through Zen UMC and GPU/HBM variants. It discovers hardware, decodes ECC/MCE/SMCA error reports, maps addresses back to csrows/channels, and exposes EDAC MC instances.
- Important symbols/configuration: `ecc_enable_override` can force-enable ECC on older systems; `scrubrates[]` implements bandwidth-to-register mapping; `per_family_init()` selects ops and hardware IDs by family/model; three ops sets exist: `dct_ops`, `umc_ops`, and `gpu_ops`.
- Dependencies: x86 CPU-family matching, AMD northbridge helpers, PCI config space, SMN access, MSRs, MCE/SMCA decode callbacks, optional GHES exclusion (`ghes_get_devices()`), and EDAC core MC/PCI registration. Debug builds add sysfs debug and hardware injection attributes.
- Integration role: one EDAC MC instance is probed per AMD NB node via `probe_one_instance()`. Older families register `decode_bus_error()` and optionally a generic EDAC PCI control; Zen-era families register `decode_umc_error()`. Hardware-topology decoding is split between DCT-era address translation and UMC/GPU channel extraction.
- Risks: this file is highly generation-specific and stateful. Address decoding includes interleave, hoist, spare, and GPU node-ID fixups; mistakes here misattribute errors. `ecc_enable_override` mutates hardware reporting state and must later restore BIOS settings. Debug injection paths disable caches globally and poke NB array registers, which is inherently invasive.
- Study notes: the core pattern is `family/model -> ops -> register harvest -> ECC capability check -> layer sizing -> EDAC registration`. For comprehension, treat DCT-era and UMC/GPU-era flows as separate architectures sharing only the EDAC front-end.

## `sources/bpf-next/drivers/edac/amd64_edac.h`
- Purpose: companion header for `amd64_edac.c`, defining register offsets, address-decoding helpers, controller-private structs, and the per-family ops interface.
- Important symbols: `struct amd64_pvt` holds raw register snapshots, topology, family flags, UMC data, and injection state; `struct low_ops` abstracts family-specific behavior. Helpers like `get_dram_base()`, `get_dram_limit()`, `dram_intlv_en()`, and `extract_syndrome()` encode the address-translation model used in the `.c` file.
- Dependencies/integration: pulls in EDAC, PCI, MSR, CPU ID, and AMD MCE helpers. Macros such as `amd64_read_pci_cfg()` wrap logged config-space accesses; inline cache disable/enable helpers support debug injection.
- Risks: this header is dense with silicon-specific register semantics and model-dependent helper behavior, especially for DCT interleave/hoist and UMC register versioning (`zn_regs_v2`). Small changes here can silently alter decoding across many code paths.
- Study notes: the long SysAddr/DramAddr/InputAddr comment is foundational; most of the large `.c` file is implementing that model for different AMD generations.

## `sources/bpf-next/drivers/edac/amd76x_edac.c`
- Purpose: legacy PCI EDAC driver for AMD 761/762 memory controllers using polling of controller status registers.
- Important symbols: `AMD76X_ECC_MODE_STATUS`, `AMD76X_DRAM_MODE_STATUS`, and `AMD76X_MEM_BASE_ADDR` define the small MMIO/PCI config interface. `amd76x_get_error_info()` fetches and clears CE/UE status; `amd76x_init_csrows()` derives csrow geometry from base/mask registers.
- Dependencies: plain PCI driver model, EDAC MC core, and optional generic EDAC PCI control object. No OF/ACPI/SMN/MSR complexity is present here.
- Integration role: `amd76x_probe1()` allocates a 2-layer EDAC MC (`8` chip-select rows, `1` channel), maps hardware ECC mode to EDAC capability, installs polling via `mci->edac_check`, and registers a matching PCI control node.
- Risks: row/page attribution is simplistic and legacy-specific; error handling reports the first page of the row rather than a precise fault address. The file assumes a single controller instance for the PCI control object. There is no interrupt path, so detection latency depends on EDAC polling mode.
- Study notes: this is a compact reference for an older EDAC style: direct PCI config polling, minimal abstraction, and straightforward csrow population from controller masks.
