## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bar/tu102.c`
Purpose: TU102 BAR subdevice glue, specializing BAR1/BAR2 init/fini/wait register programming around the shared `gf100_bar` implementation. Important symbols: `tu102_bar_bar1_*`, `tu102_bar_bar2_*`, `tu102_bar`, `tu102_bar_new`; BAR instance addresses come from `bar->bar[n].inst` and are shifted by 12, with `bar2_halve` folding into bit `0x40000000`. Dependencies/integration: uses nvkm MMIO helpers, `gf100` BAR vmm hooks, and switches to `r535_bar_new_()` when `nvkm_gsp_rm()` says GSP RM owns setup. Risks/study: waits only poll fixed status bits in `0xb80f50` with no explicit error reporting here; GSP-vs-legacy construction split is the main integration boundary.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/Kbuild`
Purpose: build manifest for the BIOS parsing/shadowing subsystem. Important configuration: appends all parser, table, and shadow-source objects into `nvkm-y`, including special tables like `M0203.o`/`P0260.o`. Integration role: defines which BIOS helpers are linked into Nouveau. Study note: the list is a good subsystem map; ordering is not logic-critical here but shows feature breadth.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/M0203.c`
Purpose: parser for BIOS `M0203` tables, apparently used to translate RAM strap / RAMCFG-related metadata. Important symbols: `nvbios_M0203Te/Tp` parse table header/body, `Ee/Ep` parse entries, and `Em` matches an entry for a given `ramcfg`; only version `0x10` is recognized. Dependencies/integration: depends on BIT `'M'` discovery via `bit_entry()`, low-level `nvbios_rd*()`, and feeds `ramcfg.c` through `nvbios_M0203Em()`. Risks/study: unsupported table versions or unknown `M0203T.type` only warn and stop; matching semantics are narrow (`M0203T_TYPE_RAMCFG` only).

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/M0205.c`
Purpose: parser for BIOS `M0205` tables with nested subentries. Important symbols: `nvbios_M0205Te/Tp` parse top-level header and `freq`, `Ee/Ep` parse entries, `Se/Sp` parse subentries; version `0x10` only. Dependencies/integration: BIT `'M'` entry, `nvbios_rd*()`, and structure definitions from `M0205.h`. Risks/study: table math depends on `(entry_len + snr * ssz)` packing; malformed counts can silently produce zero return and no diagnostics here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/M0209.c`
Purpose: parser for BIOS `M0209` tables, including bit-packed subentry decoding. Important symbols: `nvbios_M0209Te/Ee/Ep/Se/Sp`; `Sp` uses `M0209E.modulo` and `bits` to unpack repeated fields into `info->data[]`. Dependencies/integration: BIT `'M'`, `ARRAY_SIZE`, and `nvbios_rd32()` for cross-byte extraction. Risks/study: `1ULL << M0209E.bits` assumes sane bit widths; this code is sensitive to malformed BIOS values and is worth tracing with concrete table samples.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/P0260.c`
Purpose: parser for BIOS `P0260` data in BIT `'P'`, exposing two adjacent arrays (`E` entries and `X` entries). Important symbols: `nvbios_P0260Te`, `Ee/Ep`, `Xe/Xp`; version `0x10` only, with fixed element sizes of 4 bytes. Dependencies/integration: BIT `'P'` lookup and raw `nvbios_rd32()` entry extraction. Risks/study: header fields partly hardcoded (`len=4`, `xsz=4`), so format changes would need code updates.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/base.c`
Purpose: core BIOS image access and subdev construction. Important symbols: `nvbios_addr()` handles image0/imaged pointer rebasing and OOB checks, `nvbios_rd08/16/32`, `nvbios_extend`, `nvkm_bios_new`; constructor shadows ROM, discovers image layout, BMP/BIT offsets, and BIOS version fields. Dependencies/integration: central dependency of nearly every BIOS parser; uses `nvbios_shadow()`, `nvbios_image()`, `bit_entry()`, BMP helpers, kernel allocation, and subdev lifecycle hooks. Risks/study: pointer rebasing via `image0_size`/`imaged_addr` is subtle and critical to multi-image BIOS correctness; `nvbios_extend()` preserves previous buffer on alloc failure.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/bit.c`
Purpose: generic parser for entries in the BIOS BIT directory. Important symbol: `bit_entry()` scans `bios->bit_offset`, reading entry stride from offset `+9` and total entries from `+10`, then fills `struct bit_entry`. Dependencies/integration: foundational helper used by most BIOS table parsers. Risks/study: returns `-EINVAL` if BIT signature was never found and `-ENOENT` for missing IDs; callers often treat these quietly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/boost.c`
Purpose: parser for performance boost tables in BIT `'P'`. Important symbols: `nvbios_boostTe/Ee/Ep/Em/Se/Sp`; entries expose `pstate`, min/max frequencies, and subentries expose a `domain`, percentage, and min/max bounds. Dependencies/integration: BIT `'P'` and frequency scaling convention of multiplying stored units by 1000. Risks/study: version handling is minimal (`0x11` table layout only at top level); callers must carry returned `cnt/len` to parse subentries correctly.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/conn.c`
Purpose: parses connector metadata tables referenced from DCB. Important symbols: `nvbios_connTe/Tp/Ee/Ep`; versions `0x30` and `0x40` decode connector `type`, `location`, HPD, DP, DI, SR, and LCDID fields. Dependencies/integration: depends on `dcb_table()` and is later consumed by init scripts via `init_conn()`. Risks/study: short entry lengths are tolerated with partial decoding; bitfield packing across bytes is format-sensitive.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/cstep.c`
Purpose: parser for `cstep` clock/voltage stepping tables from BIT `'P'`. Important symbols: `nvbios_cstepTe/Ee/Ep/Em/Xe/Xp`; base entries map `pstate -> index`, extra entries provide `freq`, `voltage`, and two unknown bytes. Dependencies/integration: BIT `'P'`, raw BIOS reads, likely used by clock/power code outside this slice. Risks/study: some fields remain named `unkn[]`, so the format is only partly understood.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/dcb.c`
Purpose: parses the Device Control Block and output descriptors. Important symbols: `dcb_table()`, `dcb_outp*()`, `dcb_outp_match()`, `dcb_outp_foreach()`; supports multiple historical DCB formats and validates signatures like `0x4edcbdcb`. Dependencies/integration: core display BIOS dependency used by connector, GPIO, I2C, extdev, DP, and init paths; also maps output config into normalized `struct dcb_output`. Risks/study: old DCB versions intentionally return “no useful data”; output parsing only supports `ver >= 0x20`, and DP bandwidth/lane mapping logic is partly policy.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/disp.c`
Purpose: parses display script tables reached from BIT `'U'`. Important symbols: `nvbios_disp_table/entry/parse`, `nvbios_outp_*`, `nvbios_ocfg_*`, `nvbios_oclk_match`; output entries carry type/mask plus up to three script pointers. Dependencies/integration: bridges BIOS display tables to runtime output matching and clock-compare selection. Risks/study: matching loops rely on `*ver` being zeroed on failure to terminate properly; older versions force “match any link” behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/dp.c`
Purpose: DisplayPort BIOS parser for per-output scripts and per-link training config. Important symbols: `nvbios_dp_table`, `nvbios_dpout_*`, `nvbios_dpcfg_*`; versions `0x20`..`0x42` have materially different layouts, and `dpcfg_match()` either computes an index or scans entries. Dependencies/integration: used by display init logic, especially `INIT_GENERIC_CONDITION` for DP flags and likely DP link training elsewhere. Risks/study: version branching is dense; the computed index formula for `>=0x30` is a key study point because bad version/header assumptions will misaddress tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/extdev.c`
Purpose: parser for “external device” tables referenced from DCB, such as external sensors/controllers. Important symbols: `extdev_table()`, `nvbios_extdev_skip_probe()`, `nvbios_extdev_parse()`, `nvbios_extdev_find()`. Dependencies/integration: relies on DCB version `0x30/0x40/0x41`; consumed by ICCSENSE parsing to determine resistor-channel count by chip type. Risks/study: only a few DCB versions are accepted, and unsupported layouts simply look absent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/fan.c`
Purpose: parses the dedicated fan table in BIT `'P'`. Important symbols: `nvbios_fan_table`, `nvbios_fan_entry`, `nvbios_fan_parse`; entry 0 yields control type, duty bounds, and PWM frequency. Dependencies/integration: fills `struct nvbios_therm_fan` for thermal/fan control code. Risks/study: only table version `0x10` is handled and type `1` vs `2` is explicitly not understood.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/gpio.c`
Purpose: parses DCB GPIO tables and optional extended XPIO banks. Important symbols: `dcb_gpio_table/entry/parse/match`; parser handles pre-`0x40`, `0x40`, and `0x41+` packing differences and exposes normalized `dcb_gpio_func`. Dependencies/integration: uses `dcb_table()` and `dcb_xpio_table()`; init scripts and GPIO reset logic depend on these mappings. Risks/study: contains legacy fallback for DCB 2.2 TVDAC GPIOs; version-specific bitfield decoding is brittle.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/i2c.c`
Purpose: parses BIOS I2C bus descriptors from DCB or BMP fallbacks. Important symbols: `dcb_i2c_table/entry/parse`; normalizes several bus types (`NV04_BIT`, `NVIO_BIT`, `NVIO_AUX`, `PMGR`, etc.) into `drive/sense/share/auxch`. Dependencies/integration: foundational for scripts and display code selecting BIOS-described I2C/AUX buses. Risks/study: versions `>=0x42` are rejected; BMP fallback uses hardcoded offsets and defaults, so legacy cards behave differently from DCB-backed ones.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/iccsense.c`
Purpose: parses current-sense (`ICCSENSE`) tables and expands them into per-rail resistor/config data. Important symbols: `nvbios_iccsense_table()` and `nvbios_iccsense_parse()`, which allocates `rail[]`, decodes version `0x10/0x20`, and inspects `extdev.type` to decide resistor count. Dependencies/integration: BIT `'P'`, extdev parser, kernel allocation; likely feeds power monitoring. Risks/study: parsing skips invalid extdev entries silently; memory ownership of allocated `rail[]` matters outside this file.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/image.c`
Purpose: enumerates ROM images and reads PCIR/NPDE metadata. Important symbols: `nvbios_imagen()` validates ROM signatures and reads `pcir` plus optional `npde`; `nvbios_image()` iterates images while temporarily disabling `imaged_addr` rebasing. Dependencies/integration: used by `nvkm_bios_new()` and `shadow.c` to size/follow multi-image ROMs. Risks/study: image type `0x70` is treated specially as always-last; rebasing suppression is easy to miss when debugging image walking.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/init.c`
Purpose: full interpreter for NVIDIA VBIOS init scripts. Important symbols: execution-state helpers (`init_exec*`), access wrappers (`init_rd32`, `init_wri2cr`, `init_rdauxr`, etc.), table locators (`init_table_`), dozens of opcode handlers, the `init_opcode[]` dispatch table, `nvbios_exec()`, and `nvbios_post()`. Dependencies/integration: ties BIOS tables to live hardware programming across MMIO, VGA CRTC, GPIO, I2C, AUX, PLL, DCB/connector/DP data, and devinit; this is the main BIOS-to-hardware bridge. Risks/study: extremely stateful and version-sensitive; misparsed tables can write arbitrary registers, nested script flow is subtle, and there is at least one suspicious line in `init_zm_reg_indirect()` writing to `addr` instead of `reg`, worth close review.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/mxm.c`
Purpose: parses MXM mapping tables and provides fallback hardcoded connector mappings for older chips. Important symbols: `mxm_table()`, `mxm_sor_map()`, `mxm_ddc_map()`, plus chipset-specific static mapping arrays. Dependencies/integration: BIT `'x'` and BIOS version/chipset fields; likely used in laptop MXM display routing. Risks/study: hardcoded fallback tables are heuristic and chipset-limited; unsupported chips only warn and return zero mappings.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/npde.c`
Purpose: parses the NPDE extension after PCIR in ROM images. Important symbols: `nvbios_npdeTe()` aligns to a 16-byte boundary after PCIR and validates `"NPDE"`, `nvbios_npdeTp()` extracts image size and last-image flag. Dependencies/integration: used by `image.c` for non-`0x70` image sizing. Risks/study: the assignment inside `if (data = ...)` is intentional but easy to misread during review.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pcir.c`
Purpose: parser for the standard PCIR/RGIS/NPDS ROM header. Important symbols: `nvbios_pcirTe()` locates the PCIR block from ROM offset `0x18`, and `nvbios_pcirTp()` extracts vendor/device/class/image metadata. Dependencies/integration: base dependency for image walking and ROM validation. Risks/study: supports three signatures, not just `PCIR`; callers rely on `image_size * 512`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/perf.c`
Purpose: parses BIOS performance-state tables across many historical versions. Important symbols: `nvbios_perf_table/entry/Ep/Se/Sp`, `nvbios_perf_fan_parse`; decodes clocks, voltages, scripts, PCIe speed/width hints, and nested subentries. Dependencies/integration: BIT `'P'`, BMP fallback, PCIe enum constants, and many clock/power tables elsewhere. Risks/study: layout branches are numerous and chipset-specific memory scaling exists (`*1000` vs `*2000`); new versions will silently fail by returning zero.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pll.c`
Purpose: maps PLL logical IDs/registers and parses PLL limit tables. Important symbols: legacy mapping arrays (`nv04_pll_mapping`, etc.), `pll_limits_table()`, `pll_map_reg/type()`, `nvbios_pll_parse()` which fills `struct nvbios_pll` across versions `0x00`..`0x50`. Dependencies/integration: BIT `'C'`, BMP fallback, MMIO/VGA reads for refclk quirks, and consumers that compute/program clock PLLs. Risks/study: this file mixes table-driven and chipset-hardcoded fallback logic; version-specific fields are dense, and correctness depends heavily on chip generation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/pmu.c`
Purpose: parses PMU firmware region descriptors from BIT `'p'`. Important symbols: `nvbios_pmuTe/Ee/Ep` and `nvbios_pmuRm()`, which resolves addresses/sizes for PMU init args, boot, code, and data segments in both BIOS and PMU address spaces. Dependencies/integration: BIT `'p'`, image layout knowledge, and PMU firmware loading code elsewhere. Risks/study: header version is only loosely interpreted (“maybe?” comment), so this is a format area with lower confidence.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/power_budget.c`
Purpose: parses BIOS power-budget tables and exposes header plus per-entry watt values. Important symbols: `nvbios_power_budget_table()`, `nvbios_power_budget_header()`, `nvbios_power_budget_entry()`; supports versions `0x20` and `0x30`. Dependencies/integration: BIT `'P'`; consumers get `cap_entry`, entry count, and min/avg/max watt fields. Risks/study: header validation checks `cap_entry` bounds but leaves some version-dependent semantics opaque.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/priv.h`
Purpose: private BIOS subsystem declarations. Important symbols/config: `struct nvbios_source` describes a BIOS shadow source with capability flags like `rw`, `ignore_checksum`, `no_pcir`, `require_checksum`; extern declarations enumerate all source backends. Integration role: shared contract between `shadow.c` and backend implementations. Study note: the flags explain shadow scoring behavior.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/ramcfg.c`
Purpose: resolves RAM configuration strap counts and translated RAMCFG index. Important symbols: `nvbios_ramcfg_count()`, `nvbios_ramcfg_index()`, local `nvbios_ramcfg_strap()`; BIT `'M'` v2 prefers `M0203` matching before falling back to simple translation tables. Dependencies/integration: consumed heavily by init-script RAM-restrict opcodes and memory timing selection. Risks/study: hardware strap reads from `0x101000` are cached in init logic for safety; version 2 behavior is layered and easy to misinterpret.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/rammap.c`
Purpose: parses RAM map entries and RAM config subentries, including synthetic conversion from perf entries. Important symbols: `nvbios_rammapTe/Ee/Ep/Em/Se/Sp`, plus `*_from_perf` helpers; versions `0x10` and `0x11` decode many bitfields into `struct nvbios_ramcfg`. Dependencies/integration: BIT `'P'`, timing/ramcfg logic, and code that coalesces memory straps with performance states. Risks/study: many fields are only partially understood and named by offsets/masks, so this is format-recovery code more than polished API.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadow.c`
Purpose: chooses and loads the “best” BIOS image from multiple possible sources. Important symbols: `struct shadow`, `shadow_fetch()`, `shadow_image()`, `shadow_method()`, firmware fallback backend, `nvbios_shadow()`. Dependencies/integration: orchestrates all `nvbios_source` backends, ROM image parsing, checksum scoring, user override via `NvBios`, and final buffer ownership for `nvkm_bios_new()`. Risks/study: scoring policy is subtle and backend flags materially affect selection; memory ownership is transferred by swapping `bios->data` out after each probe.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowacpi.c`
Purpose: ACPI `_ROM` BIOS shadow backend, with fast and slow read strategies. Important symbols: `acpi_read_bios()`, `acpi_read_fast()`, `acpi_read_slow()`, `acpi_init()`, and exported `nvbios_acpi_fast` / `nvbios_acpi_slow`. Dependencies/integration: ACPI/X86-only, plugged into `shadow.c` as alternative BIOS sources. Risks/study: fast mode deliberately violates ACPI’s 4 KiB expectation and relies on scoring fallback to slow mode if the platform truncates reads.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowof.c`
Purpose: OpenFirmware BIOS shadow backend for PowerPC. Important symbols: `of_init/read/size/fini` and exported `nvbios_of`; reads `NVDA,BMP` from device tree and marks source as `ignore_checksum` and `no_pcir`. Dependencies/integration: only active under `__powerpc__`, otherwise exports an empty source struct. Risks/study: because `no_pcir` is set, `shadow.c` treats the whole blob as a single image.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowpci.c`
Purpose: BIOS shadow backends that map the PCI ROM either through standard PCI ROM enable/map APIs or platform ROM addresses. Important symbols: `pcirom_init/read/fini`, `platform_init/fini`, exported `nvbios_pcirom` and `nvbios_platform`. Dependencies/integration: used by `shadow.c` as writable ROM-backed sources. Risks/study: careful cleanup/disable ordering matters; the style `if (ret = ...)` is intentional but review-hostile.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowramin.c`
Purpose: BIOS shadow backend reading the image via PRAMIN VRAM mapping on newer GPUs. Important symbols: `pramin_init/read/fini`, exported `nvbios_ramin`; init validates display state and PRAMIN window placement, then retargets BAR0 PRAMIN to the BIOS region. Dependencies/integration: `shadow.c`, GPU generation-specific MMIO registers, and later cleanup restoring `0x001700`. Risks/study: unsafe on uninitialized hardware, so the guard logic around display-disabled / not-in-VRAM is critical.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/shadowrom.c`
Purpose: PROM shadow backend that reads BIOS from the PROM window after disabling PCI ROM shadowing. Important symbols: `nvbios_prom_init/read/fini`, exported `nvbios_prom`. Dependencies/integration: `nvkm_pci_rom_shadow()` and `shadow.c`. Risks/study: explicitly disabled for some NV40 chipsets; only covers the first 1 MiB.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/therm.c`
Purpose: parses BIOS thermal tables for sensor calibration and fan policies. Important symbols: `therm_table()`, `nvbios_therm_sensor_parse()`, `nvbios_therm_fan_parse()`; recognizes tagged entry types for thresholds, slope/offset calibration, trip points, linear fan range, etc. Dependencies/integration: BIT `'P'` and thermal management code consuming `struct nvbios_therm_sensor` / `struct nvbios_therm_fan`. Risks/study: parser is tag-driven and only supports the core domain; behavior on unknown tags is silent.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/timing.c`
Purpose: parses memory timing tables and exposes them as fields in `struct nvbios_ramcfg`. Important symbols: `nvbios_timingTe/Ee/Ep`; versions `0x10` and `0x20` are supported, with `0x20` preserving many raw packed timing words. Dependencies/integration: BIT `'P'`, RAMCFG structures, and memory setup code. Risks/study: many fields are raw/offset-named, indicating incomplete reverse engineering; callers must already have matching RAMCFG context.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/vmap.c`
Purpose: parses voltage map / parameter map tables from BIT `'P'`. Important symbols: `nvbios_vmap_table/parse/entry/entry_parse`; version `0x10` and `0x20` expose ranges and argument arrays, with `0x20` adding `mode` and `link`. Dependencies/integration: likely used by voltage or clock policy code outside this slice. Risks/study: semantics of `arg[]` fields are not evident here; version handling is narrow.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/volt.c`
Purpose: parses voltage-control tables and per-VID entries. Important symbols: `nvbios_volt_table/parse/entry/entry_parse`; supports versions `0x12`, `0x20`, `0x30`, `0x40`, `0x50`, exposing GPIO/PWM control mode, VID mask, base/step ranges, and entry voltages. Dependencies/integration: BIT `'P'` and voltage regulator control code elsewhere. Risks/study: `0x50` mixes GPIO and PWM semantics behind flag bits; range calculations depend on signed/unsigned interpretation of `step`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/vpstate.c`
Purpose: parses a VPSTATE table from BIT `'P'`, describing higher-level performance state IDs and clocks. Important symbols: `nvbios_vpstate_offset()`, `nvbios_vpstate_parse()`, `nvbios_vpstate_entry()`; only version `0x10` is recognized. Dependencies/integration: BIT `'P'`, likely power/perf state management beyond raw perf tables. Risks/study: `idx > h->ecount` check looks off by one for zero-based indexing and is worth verifying.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bios/xpio.c`
Purpose: parses extended GPIO expander (XPIO) metadata referenced from the main GPIO table. Important symbols: `dcb_xpiod_table()`, `dcb_xpio_table()`, `dcb_xpio_parse()`. Dependencies/integration: layered on top of `dcb_gpio_table()` and used indirectly by GPIO parsing. Risks/study: `dcb_xpio_parse()` populates `info` but always returns `0x0000`, which looks like a likely bug or incomplete implementation.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/Kbuild`
Purpose: build manifest for the bus subdevice implementations. Important configuration: pulls in generic base/hwsq support plus generation-specific implementations from `nv04` through `gf100`. Integration role: determines which bus backends and hardware-sequencer support are linked.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/base.c`
Purpose: generic bus subdevice wrapper. Important symbols: `nvkm_bus_intr()`, `nvkm_bus_init()`, `nvkm_bus_new_()`, and the local `nvkm_subdev_func` vtable. Dependencies/integration: delegates all real behavior to `struct nvkm_bus_func` supplied by chip-specific backends. Risks/study: very small but central; missing backend hooks would fail at runtime, not here.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/g94.c`
Purpose: G94-era bus backend, mainly customizing HWSQ execution. Important symbols: `g94_bus_hwsq_exec()`, static `g94_bus`, `g94_bus_new()`. Dependencies/integration: reuses `nv50_bus_init/intr`, writes microcode to `0x080000`, and polls `0x001308`. Risks/study: fixed 2-second timeout and MMIO addresses are hardware-specific; only HWSQ path differs from NV50.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/gf100.c`
Purpose: GF100-era bus interrupt handling and init. Important symbols: `gf100_bus_intr()`, `gf100_bus_init()`, `gf100_bus_new()`. Dependencies/integration: reports MMIO fault info from `0x009084/0x009088`, enables only bits `0x0000000e`, and refuses construction when GSP RM is active. Risks/study: GSP gating is the main architectural split; fault reporting is ratelimited but unknown interrupts get masked off aggressively.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.c`
Purpose: implements construction and encoding of hardware sequencer microcode blobs. Important symbols: `struct nvkm_hwsq`, `nvkm_hwsq_init/fini`, `nvkm_hwsq_wr32/setf/wait/wait_vblank/nsec`, and internal `hwsq_cmd()`. Dependencies/integration: final execution is delegated to `bus->func->hwsq_exec`; used by higher-level memory/clock code to batch register programming. Risks/study: encoded command stream size must fit backend `hwsq_size`; `wait_vblank` uses a heuristic on active heads and may do nothing if no head is active.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/hwsq.h`
Purpose: inline convenience layer wrapping `nvkm_hwsq` for call sites. Important symbols/config: `struct hwsq`, `struct hwsq_reg`, helpers `hwsq_reg*()`, `hwsq_init/exec/rd32/wr32/mask/setf/wait/...`; `sequence` caching avoids rereading registers within one build session. Dependencies/integration: thin API used by bus clients to compose HWSQ programs without knowing bytecode. Risks/study: stale cached `reg->data` is only invalidated by `sequence`, so reuse across sessions must respect `hwsq_init()`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/nv04.c`
Purpose: NV04-class bus backend for init and interrupt dispatch. Important symbols: `nv04_bus_intr()`, `nv04_bus_init()`, `nv04_bus_new()`. Dependencies/integration: handles generic bus errors plus GPIO-related interrupt bits, forwarding to the GPIO subdev when present. Risks/study: unknown interrupt bits are masked off permanently after logging.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/nv31.c`
Purpose: NV31-class bus backend adding MMIO fault and thermal interrupt handling. Important symbols: `nv31_bus_intr()`, `nv31_bus_init()`, `nv31_bus_new()`. Dependencies/integration: forwards GPIO and thermal subinterrupts to their subdevs and reports MMIO faults from `0x009084/0x009088`. Risks/study: `gpio` local variable shadows the `u32 gpio` stat variable; valid C, but mildly error-prone to read.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/nv50.c`
Purpose: NV50-class bus backend with HWSQ support and thermal/MMIO interrupt handling. Important symbols: `nv50_bus_hwsq_exec()`, `nv50_bus_intr()`, `nv50_bus_init()`, `nv50_bus_new()`. Dependencies/integration: base for G94 reuse; HWSQ uploads to `0x001400`, size limit is 64 dwords. Risks/study: same fixed timeout pattern as G94; unknown interrupt bits are masked out.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/bus/priv.h`
Purpose: private bus subsystem declarations. Important symbols/config: `struct nvkm_bus_func` defines backend hooks `init`, `intr`, optional `hwsq_exec`, and `hwsq_size`; declares `nvkm_bus_new_()` and shared NV50 helpers. Integration role: chip-specific bus backends plug into this interface.

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/clk/Kbuild`
Purpose: build manifest for the clock subdevice family. Important configuration: includes generic plus many generation-specific clock backends and PLL helpers, with `gk20a_devfreq.o` conditional on `CONFIG_PM_DEVFREQ`. Integration role: shows clock support spans classic desktop GPUs and Tegra-style SoCs; useful for locating future clock consumers of BIOS PLL/perf parsers.
