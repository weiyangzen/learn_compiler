## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imxrt1050.c`
- Purpose: SoC descriptor/registration file for i.MX RT1050 pinctrl; it does not implement mux logic itself, it enumerates all pads and hands them to generic `imx_pinctrl_probe()`.
- Important symbols: `enum imxrt1050_pads` defines numeric pad IDs; `imxrt1050_pinctrl_pads[]` maps each enum to `pinctrl_pin_desc`; `imxrt1050_pinctrl_info` sets `.pins`, `.npins`, and `gpr_compatible = "fsl,imxrt1050-iomuxc-gpr"`.
- Dependencies/integration: relies on `pinctrl-imx.h`, DT match `"fsl,imxrt1050-iomuxc"`, and platform registration via `arch_initcall`; the generic i.MX core must understand this pin table and GPR companion compatible.
- Risks/study notes: this is data-heavy and manually mirrored between enum and pin array, so ordering drift would silently corrupt pin numbering; `RESERVE*` pads suggest hardware holes that still occupy indices and must stay aligned with downstream mux tables.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imxrt1170.c`
- Purpose: Same pattern as RT1050, but for i.MX RT1170; defines the visible pad namespace and registers a thin platform driver.
- Important symbols: `enum imxrt1170_pads`, `imxrt1170_pinctrl_pads[]`, `imxrt1170_pinctrl_info` with `gpr_compatible = "fsl,imxrt1170-iomuxc-gpr"`, OF match `"fsl,imxrt1170-iomuxc"`.
- Dependencies/integration: generic logic is delegated to `imx_pinctrl_probe()` from the common i.MX pinctrl core; registration happens at `arch_initcall`, so this is built-in early-init style code.
- Risks/study notes: large manual tables across EMC/AD/SD/DISP banks are the main maintenance surface; like RT1050, correctness depends on one-to-one ordering between enum constants and descriptor array.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.c`
- Purpose: Core MXS/Freescale pinctrl implementation covering DT parsing, mux programming, group config programming, and pinctrl/pinmux/pinconf registration.
- Important symbols/config: `mxs_pinctrl_data` holds MMIO base and parsed SoC data; `mxs_dt_node_to_map()` translates DT nodes into mux/config maps using `fsl,drive-strength`, `fsl,voltage`, `fsl,pull-up`, and optional `reg`; `mxs_pinctrl_set_mux()` writes mux bits per pin; `mxs_pinconf_group_set()` programs drive/voltage/pull registers and caches `g->config`.
- Dependencies/integration: depends on `pinctrl-mxs.h` macros/layout, Linux pinctrl core ops, DT child-node layout, and MMIO offsets supplied in `soc->regs`; probe flow is `of_iomap()` -> `mxs_pinctrl_probe_dt()` -> `pinctrl_register()`.
- Risks: DT parsing assumes function nodes with the same name are contiguous; the code warns about this but still only the first cluster is reliable. `mxs_pinctrl_desc` is a writable global mutated per probe, which is acceptable in typical single-instance use but is shared state.
- Study notes: pure config-only nodes are recognized by missing `reg`; group names are synthesized as `"<node>.<reg>"` for muxed nodes, which matters for DT map matching and free-path ownership.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.h`
- Purpose: Shared ABI/header for the MXS pinctrl core and SoC-specific descriptors.
- Important symbols/config: register helper constants `SET/CLR/TOG`; mux ID encoding macros `MUXID_TO_PINID`, `MUXID_TO_MUXSEL`; pin config bit layout with presence bits `PULL_PRESENT`, `VOL_PRESENT`, `MA_PRESENT`; SoC description structs `mxs_function`, `mxs_group`, `mxs_regs`, `mxs_pinctrl_soc_data`.
- Dependencies/integration: `pinctrl-mxs.c` consumes these structures directly; SoC-specific drivers are expected to populate `regs`, `pins`, and pin/group/function arrays using this schema.
- Risks/study notes: `struct mxs_group.config` is only `u8`, matching the compact config encoding here; any future expansion of bitfields beyond 8 bits would break the cached representation first.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-scu.c`
- Purpose: Common i.MX SCU-backed pinctrl helpers that route pin configuration through SCFW RPC instead of direct MMIO.
- Important symbols/config: RPC message structs `imx_sc_msg_req_pad_set/get`, `imx_sc_msg_resp_pad_get`, `imx_sc_msg_gpio_set_pad_wakeup`; exported helpers `imx_pinctrl_sc_ipc_init()`, `imx_pinconf_get_scu()`, `imx_pinconf_set_scu()`, `imx_pinctrl_parse_pin_scu()`.
- Dependencies/integration: depends on `linux/firmware/imx/sci.h`, a global `pinctrl_ipc_handle`, and bit definitions from `pinctrl-imx.h` such as `BM_PAD_CTL_IFMUX_ENABLE`; intended for other i.MX pinctrl drivers to call via exported GPL symbols.
- Risks: single global IPC handle implies shared initialization ordering across SCU pinctrl users; `imx_pinconf_set_scu()` treats `num_configs == 1` as a wakeup-special case and otherwise assumes exactly two configs with `WARN_ON`, so caller contract is strict.
- Study notes: visible pin parsing for SCU mode is a 3-cell format: pin ID, mux mode, config value; mux and config are combined into one RPC write.

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-vf610.c`
- Purpose: Vybrid VF610 SoC descriptor plus one SoC-specific GPIO direction hook for the shared i.MX pinctrl core.
- Important symbols/config: `vf610_pmx_gpio_set_direction()` edits the mux register directly, toggling bit `0x2` to control input/output while keeping input buffer semantics; `vf610_pinctrl_info` sets flags `SHARE_MUX_CONF_REG | ZERO_OFFSET_VALID`, custom `gpio_set_direction`, and mux field layout `.mux_mask = 0x700000`, `.mux_shift = 20`.
- Dependencies/integration: built on top of `imx_pinctrl_probe()`, OF match `"fsl,vf610-iomuxc"`, and per-pin register metadata stored in the generic i.MX core (`ipctl->pin_regs`).
- Risks/study notes: this file mixes SoC data declaration with a behavior override because VF610 shares mux/conf registers; the direction helper returns `-EINVAL` when `mux_reg == -1`, so sparse pin tables or invalid offsets are explicitly rejected.

## `sources/bpf-next/drivers/pinctrl/intel/Kconfig`
- Purpose: Kconfig menu for Intel pinctrl/GPIO drivers, defining both the common core symbol and platform-specific frontends.
- Important symbols/config: `PINCTRL_INTEL` is the hidden common dependency selecting `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, `GPIOLIB`, and `GPIOLIB_IRQCHIP`; per-SoC options like `PINCTRL_ALDERLAKE`, `PINCTRL_CANNONLAKE`, `PINCTRL_BROXTON` select it.
- Dependencies/integration: menu depends on `(ACPI && X86) || COMPILE_TEST`; `source "drivers/pinctrl/intel/Kconfig.tng"` extends the family with Tangier-era parts not listed inline.
- Risks/study notes: some entries are `bool` while most are `tristate`, so link/load behavior varies by platform; help text embeds current platform coverage and is part of the user-facing ABI for config discoverability.

## `sources/bpf-next/drivers/pinctrl/intel/Makefile`
- Purpose: Build wiring from Kconfig symbols to Intel pinctrl object files.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_INTEL) += pinctrl-intel.o` builds the shared core; each platform symbol adds its corresponding SoC file, e.g. `pinctrl-alderlake.o`, `pinctrl-broxton.o`, `pinctrl-cannonlake.o`.
- Dependencies/integration: directly mirrors `Kconfig`; Tangier/Merrifield/Moorefield objects appear here even though their config source is delegated to `Kconfig.tng`.
- Risks/study notes: this file is the authoritative link graph for the Intel subset shown here; mismatches between `Kconfig` and `Makefile` would manifest as unresolved platform symbols or dead config options.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-alderlake.c`
- Purpose: Alder Lake family SoC data file for Intel PCH pinctrl/GPIO, covering at least Alder Lake-N and Alder Lake-S through shared generic Intel core code.
- Important symbols/config: register layout macros for N/S variants (`ADL_N_*`, `ADL_S_*`), giant `adln_pins[]`/`adls_pins[]` pin tables, `intel_padgroup` community groupings, `intel_community` arrays, and ACPI HID match table mapping HIDs to `adln_soc_data` or `adls_soc_data`.
- Dependencies/integration: depends entirely on `pinctrl-intel.h` macros such as `INTEL_GPP` and `INTEL_COMMUNITY_GPPS`; probe path is generic `intel_pinctrl_probe_by_hid`, PM uses `intel_pinctrl_pm_ops`.
- Risks: correctness is table-driven, so off-by-one pin ranges or wrong GPIO base values would break the generic core without local safeguards; some groups use `INTEL_GPIO_BASE_NOMAP`, indicating pads exposed to pinctrl but intentionally absent from gpio numbering.
- Study notes: this file is almost pure hardware description; the main thing to trace is how pin ranges are partitioned into communities/GPPs because that drives generic register addressing and GPIO numbering.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-baytrail.c`
- Purpose: Full custom pinctrl+GPIO+IRQ driver for Intel Bay Trail, not just SoC tables; it handles muxing, pinconf, gpiochip operations, interrupt routing, and suspend/resume context.
- Important symbols/config: MMIO register model (`BYT_CONF0_REG`, `BYT_VAL_REG`, `BYT_INT_STAT_REG`, `BYT_DEBOUNCE_REG`), per-community SoC descriptors for SCORE/SUS/NCORE, mux helpers `byt_set_mux()` and `byt_get_gpio_mux()`, GPIO ops, IRQ chip/handler logic, and PM save masks `BYT_CONF0_RESTORE_MASK`/`BYT_VAL_RESTORE_MASK`.
- Dependencies/integration: uses generic Intel helper tables/functions from `pinctrl-intel.h`, ACPI IDs `"INT33B2"`/`"INT33FC"`, and a single raw spinlock `byt_lock` for register serialization; `intel_pinctrl_get_soc_data()` chooses one of several UID-specific sub-blocks.
- Risks: multiple Bay Trail quirks are encoded in logic, including alternate GPIO mux values for specific pin ranges and direct-IRQ sanity handling; misuse of direct IRQ pins as outputs is only warned, not prevented. `byt_set_soc_data()` ioremaps resource 0 for each community copy, which assumes the generic core/community model matches this hardware exposure.
- Study notes: unlike newer Intel files, this is behavior-heavy and worth reading first if studying Intel GPIO semantics: it shows how groups/functions tables interact with real register programming and how IRQ valid masks are derived from firmware state.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-broxton.c`
- Purpose: SoC description file for Broxton and Apollo Lake families, partitioned into multiple UID-addressable communities.
- Important symbols/config: `BXT_*` register offsets and `BXT_COMMUNITY()` macro, many per-subdomain pin tables (`bxt_north_*`, `bxt_west_*`, etc. and corresponding `apl_*` sets), grouped mux functions via `intel_pingroup`/`intel_function`, and ACPI/platform ID tables that select either `bxt_pinctrl_soc_data` or `apl_pinctrl_soc_data`.
- Dependencies/integration: probe uses generic `intel_pinctrl_probe_by_uid`, not per-HID, so UID in the SoC data is significant; PM uses shared `intel_pinctrl_pm_ops`.
- Risks: this file is long because it encodes two related but distinct SoC families in one translation unit; maintenance risk is mostly data duplication and keeping UID-to-subcommunity ordering aligned with firmware enumeration.
- Study notes: some groups intentionally share pins with different function modes, e.g. `uart0b`/`uart1b`/`uart3`; when reading, separate “pads visible in a community” from “pinmux function choices” because both are declared here.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cannonlake.c`
- Purpose: Cannon Lake PCH SoC description for both H and LP variants, again mostly data for the generic Intel pinctrl core.
- Important symbols/config: `CNL_LP_*`/`CNL_H_*` register offsets, pin tables `cnlh_pins[]` and `cnllp_pins[]`, function groups for SPI/UART/I2C, and community partitions using `INTEL_GPP` with some `INTEL_GPIO_BASE_NOMAP` groups for non-GPIO-only blocks like SPI/JTAG/HVCMOS.
- Dependencies/integration: bound via ACPI HIDs `"INT3450"` and `"INT34BB"` and probed by `intel_pinctrl_probe_by_hid`; all register semantics are assumed by the generic `pinctrl-intel` core through the community descriptors.
- Risks: LP variant includes mixed-mode groups with per-pin mode arrays (`cnllp_spi0_modes`, etc.), so mode correctness is less trivial than simple uniform-group files; errors here would affect only certain pins within a function.
- Study notes: this file is a good example of how Intel’s generic core consumes three layers of description: flat pin list, functional grouping, and community/GPP register topology.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cedarfork.c`
- Purpose: Cedar Fork PCH description file with west/east community partitioning and no custom mux/group functions in the visible code.
- Important symbols/config: `CDF_*` register offset macros, exhaustive `cdf_pins[]` list, `cdf_community0_gpps[]` and `cdf_community1_gpps[]`, `cdf_soc_data`, ACPI match `"INTC3001"`.
- Dependencies/integration: generic Intel probe path `intel_pinctrl_probe_by_hid`; this file provides only topology/pin inventory, so any mux/GPIO behavior is inherited from the common Intel core.
- Risks/study notes: absence of explicit `groups`/`functions` means the visible role is likely GPIO/pad exposure rather than richer mux selection in this file; community ranges are dense and must stay consistent with hardware register blocks.

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cherryview.c`
- Purpose: Full Cherryview/Braswell pinctrl/GPIO driver with custom register access, pinmux, pinconf, GPIO IRQ routing, ACPI MMIO address-space handler, and suspend/resume handling.
- Important symbols/config: CHV pad register definitions (`CHV_PADCTRL0/1`, `CHV_INTSTAT`, `CHV_INTMASK`), four per-UID SoC blocks (`southwest`, `north`, `east`, `southeast`), shared `chv_lock` due to silicon erratum, and custom IRQ line bookkeeping in `intel_community_context.intr_lines`.
- Dependencies/integration: uses generic Intel grouping helpers for tables but custom runtime logic for mux/config/GPIO; installs an ACPI address space handler per community `acpi_space_id`, and probes through ACPI HID `"INT33FF"`.
- Risks: several firmware-compatibility quirks are embedded, including DMI-based IRQ-domain masking behavior and tolerance for BIOS-programmed interrupt routing. Locked pads (`CFGLOCK`) sharply limit what software may change and cause `-EBUSY` in multiple paths.
- Study notes: unlike table-only Intel files, this one is register-model specific; key behaviors to follow are GPIO-mode transitions, interrupt-line remapping when BIOS picked conflicting lines, and the suspend/resume path that restores pad state while respecting locked pads.
