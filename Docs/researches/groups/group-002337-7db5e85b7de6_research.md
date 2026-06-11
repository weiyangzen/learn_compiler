## `sources/bpf-next/drivers/mtd/nand/raw/cadence-nand-controller.c`
- Purpose: full platform driver for Cadence HPNFC NAND controllers. It mixes three hardware modes described in the header comment: `CDMA` for page/block operations, generic command mode for arbitrary NAND op sequences, and SDMA/PIO-style paths for generic data phases.
- Important symbols/config:
  - Large register/mask block defines controller, BCH, PHY, timing, generic-command, and CDMA descriptor ABI.
  - Core state lives in `struct cdns_nand_ctrl`; per-chip state in `struct cdns_nand_chip`; on-wire DMA descriptor in `struct cadence_nand_cdma_desc`.
  - NAND controller hooks are `cadence_nand_controller_ops` with `attach_chip`, `exec_op`, and `setup_interface`.
  - ECC capability discovery is runtime-driven via `cadence_nand_read_bch_caps()`, `nand_ecc_choose_conf()`, and per-chip `corr_str_idx`.
- Dependencies/integration:
  - Uses Linux raw NAND core, MTD, OF/platform probing, DMA mapping, optional DMAEngine memcpy for slave DMA, IRQ/completion synchronization, and NAND op parser patterns.
  - Integrates page I/O through `chip->ecc.*` callbacks, generic command execution through `nand_op_parser_exec_op()`, and DT child nodes as separate chips/CS assignments.
  - Timing setup is split across SDR and NVDDR helpers, with board tuning from `cdns,board-delay-ps` and match data such as `if_skew` / `has_dma`.
- Risks:
  - `cadence_nand_init()` dereferences `cdns_ctrl->dmac->device` even when `has_dma` is false, which looks like a null-deref path.
  - IRQ wait paths are inconsistent about `reinit_completion()`, so stale completions are a study point for missed/early wakeups.
  - `cadence_nand_set_timings()` does not restore every NVDDR-related register cached in `struct cadence_nand_timings`; multi-chip retiming may be incomplete.
  - Data layout code for raw/OOB paths is intricate and BBM/OOB/ECC interleaving sensitive.
- Study notes: follow the flow `probe -> cadence_nand_init -> cadence_nand_chips_init -> nand_scan -> attach_chip`; then trace I/O paths `read_page/write_page`, `read_page_raw/write_page_raw`, and generic `exec_op` dispatch. The ECC/OOB policy is tightly coupled to controller metadata size and skip-bytes registers.

## `sources/bpf-next/drivers/mtd/nand/raw/cafe_nand.c`
- Purpose: PCI NAND driver for the OLPC CAFÉ / Marvell `88ALP01` controller using the legacy raw-NAND command interface plus controller-specific DMA and Reed-Solomon ECC handling.
- Important symbols/config:
  - `struct cafe_priv` stores MMIO base, DMA buffer/address, cached control words `ctl1/ctl2`, and RS codec state.
  - Module parameters (`usedma`, `skipbbt`, `debug`, `regdebug`, `checkecc`, `timing[]`) materially change behavior.
  - `cafe_nand_cmdfunc()` is the central legacy command sequencer; ECC correction is in `cafe_nand_read_page()`.
  - Custom BBT descriptors differ for 2 KiB vs 512-byte page devices.
- Dependencies/integration:
  - Depends on PCI, MTD/raw NAND legacy callbacks, `rslib` (`init_rs_non_canonical`, `decode_rs16`), coherent DMA, and partition probing via `cmdlinepart`/`RedBoot`.
  - `attach_chip` allocates DMA, sets ECC geometry (`bytes=14`, `strength=4`), installs BBT descriptors and OOB layout, then higher layers use normal `nand_scan()`.
- Risks:
  - The driver is heavily legacy: polling loops in `cafe_nand_cmdfunc()` dominate completion, while the IRQ handler mainly acks status.
  - ECC correction code manually maps 12-bit RS symbols into payload/OOB bytes; this is fragile and hard to audit.
  - DMA is intentionally disabled during identification and later re-enabled, so behavior depends on attach ordering.
- Study notes: understand the controller by tracing `cafe_nand_cmdfunc()` first, then `cafe_nand_read_page()` for ECC flow, then `cafe_nand_attach_chip()` for final geometry/BBT decisions. The `ctl2` bit `BIT(30)` is the autogenerate-ECC switch for writes.

## `sources/bpf-next/drivers/mtd/nand/raw/cs553x_nand.c`
- Purpose: driver for AMD CS5535/CS5536 Geode companion-chip NAND controllers discovered through MSRs, with MMIO execution of generic NAND operations and simple 1-bit Hamming ECC.
- Important symbols/config:
  - MSR constants discover controller presence, BARs, and flash-vs-IDE pin muxing.
  - `struct cs553x_nand_controller` combines `nand_controller`, `nand_chip`, and MMIO base.
  - `cs553x_exec_op()` walks generic NAND operations instruction-by-instruction through `cs553x_exec_instr()`.
  - ECC is host-side hardware-assisted: `cs_enable_hwecc()`, `cs_calculate_ecc()`, and `rawnand_sw_hamming_correct`.
- Dependencies/integration:
  - Uses x86 `rdmsrq()`, direct `ioremap()`, raw NAND op API, and flash BBT support.
  - Module init scans up to four controller slots, instantiates each with `nand_scan()`, then registers MTD devices in a second pass.
- Risks:
  - PIO/I/O-port mode is explicitly unsupported; only MMIO BARs work.
  - `cs553x_cleanup()` dereferences `controllers[i]` before checking whether it is NULL, which looks like a teardown bug.
  - Timing MSRs are defined but not actively programmed here; the driver assumes firmware/platform setup.
- Study notes: the probe path is unusual because it is pure `module_init` hardware discovery, not PCI/platform. Start at `cs553x_init()`, then `cs553x_init_one()`, then the generic `exec_op` path.

## `sources/bpf-next/drivers/mtd/nand/raw/davinci_nand.c`
- Purpose: DaVinci/Keystone platform NAND driver for TI AEMIF-connected NAND, supporting generic NAND ops plus either 1-bit Hamming ECC or controller-specific 4-bit BCH-like syndrome correction.
- Important symbols/config:
  - `struct davinci_nand_pdata` carries masks, chipselect wiring, partition defaults, ECC mode/bits, and BBT overrides.
  - `struct davinci_nand_info` stores controller/chip state, mapped command window, AEMIF timing base, current chipselect, and clock.
  - ECC paths split between `nand_davinci_*_1bit()` and `nand_davinci_*_4bit()` families.
  - OOB layouts are specialized for 4-bit ECC on small and large page devices.
- Dependencies/integration:
  - Uses platform/OF properties, TI AEMIF timing API, raw NAND generic ops, MTD partition registration, and global serialization for 4-bit ECC hardware (`ecc4_busy`).
  - `davinci_nand_setup_interface()` translates NAND SDR timing requirements into AEMIF chipselect timing registers.
  - Probe wires `nand_controller_ops` with `attach_chip`, `exec_op`, and `setup_interface`, then calls `nand_scan()`.
- Risks:
  - The 4-bit ECC path is globally serialized across the whole AEMIF domain; only one such user can exist at a time.
  - `ecc4_busy` is set based on `ecc_bits == 4`, but removal clears it based on `chip->ecc.placement == NAND_ECC_PLACEMENT_INTERLEAVED`; that asymmetry is worth verifying.
  - 4-bit correction code depends on hardware syndrome/address calculation sequencing and busy polling, so suspend/resume and error-state handling are sensitive.
- Study notes: separate three concerns when reading this file: OF/platform-data parsing, AEMIF timing setup, and ECC mode selection. The 4-bit path intentionally avoids the normal interleaved OOB model in some cases because of BBM/OOB update constraints.

## `sources/bpf-next/drivers/mtd/nand/raw/denali.c`
- Purpose: shared core for Denali NAND controllers, abstracting host interface style, IRQ/DMA/PIO transfers, ECC configuration, raw/OOB page layout, timing setup, and chip registration.
- Important symbols/config:
  - Host access abstraction: `host_read/host_write` point to direct or indexed implementations.
  - IRQ/completion state is in `struct denali_controller`; per-chip/per-bank state is in `struct denali_chip` / `struct denali_chip_sel`.
  - Data paths split into raw helpers (`denali_read_raw`, `denali_write_raw`), page ECC helpers (`denali_read_page`, `denali_write_page`), and generic op execution (`denali_exec_op`).
  - ECC handling has two models: `DENALI_CAP_HW_ECC_FIXUP` for summarized hardware correction info, otherwise software fixup from per-error registers.
- Dependencies/integration:
  - Depends on `denali.h` register ABI, raw NAND core, DMA mapping, IRQs, MTD OOB layout, and frontend-specific capability tables.
  - `denali_init()` initializes controller-wide runtime state; `denali_chip_init()` binds one NAND chip and registers its MTD device.
  - Shared by both DT and PCI frontends.
- Risks:
  - `denali_hw_ecc_fixup()` only increments corrected stats by the controller-reported maximum per sector, not total corrected bits; the code calls this a compromise.
  - `denali_exec_waitrdy()` ignores per-instruction timeout values and instead uses the generic IRQ wait timeout path.
  - Raw payload/OOB transfer helpers are highly layout-sensitive around `oob_skip_bytes`, especially for interleaved ECC and BBM preservation.
- Study notes: read in layers: `denali_init()` for controller policy, `denali_chip_init()` for NAND integration, `denali_page_xfer()` for DMA/PIO choice, then the ECC fixup functions. This file is the real behavior center; DT/PCI files are mostly transport wrappers.

## `sources/bpf-next/drivers/mtd/nand/raw/denali.h`
- Purpose: shared register map, bitfield definitions, controller/chip struct definitions, capability flags, and exported core API for Denali frontends.
- Important symbols/config:
  - Register offsets and field macros cover controller configuration, timing, ECC reporting, DMA, per-bank interrupts, and feature discovery.
  - `struct denali_chip_sel` caches per-CS timing register images.
  - `struct denali_chip` wraps `nand_chip` plus a flexible array of chipselect mappings.
  - `struct denali_controller` is the frontend-populated contract for clocks, MMIO regions, IRQ, capabilities, OOB skip, ECC caps, and host/DMA callbacks.
  - Public entry points: `denali_calc_ecc_bytes()`, `denali_chip_init()`, `denali_init()`, `denali_remove()`.
- Dependencies/integration:
  - Included by `denali.c` and frontend drivers; this header is the ABI boundary inside the driver family.
  - Encodes assumptions about controller revisions (`FEATURES`, `REVISION`) and capability flags like `DENALI_CAP_HW_ECC_FIXUP` / `DENALI_CAP_DMA_64BIT`.
- Risks:
  - Field semantics vary by IP revision in a few places (`FEATURES__N_BANKS`, old/new interrupt bits, `ADDR_2_DATA` width), so consumers must interpret macros with version context.
  - The flexible-array/per-bank timing cache means frontend code must size `struct denali_chip` correctly.
- Study notes: treat this as the hardware contract. When reading `denali.c`, cross-reference macros here to understand which register writes are policy vs. hard ABI requirements.

## `sources/bpf-next/drivers/mtd/nand/raw/denali_dt.c`
- Purpose: Device Tree frontend for Denali controllers, mapping compatibles to ECC capabilities and controller quirks, handling clocks/resets/resources, and instantiating child NAND chips from DT `reg` banks.
- Important symbols/config:
  - `struct denali_dt` embeds `struct denali_controller` plus three clocks and two resets.
  - `struct denali_dt_data` carries per-compatible overrides: fixed revision, capability flags, OOB skip bytes, and ECC caps.
  - ECC caps are declared with `NAND_ECC_CAPS_SINGLE(...)` for SoCFPGA and UniPhier variants.
  - Child chip parsing is in `denali_dt_chip_init()`.
- Dependencies/integration:
  - Uses OF match data, named MMIO resources (`denali_reg`, `nand_data`), reset controller API, and core helpers `denali_init()` / `denali_chip_init()`.
  - Probe order matters: enable clocks, deassert `rst_reg` before `rst`, wait for bootstrap, initialize core, then walk child nodes.
- Risks:
  - Reset sequencing is hardware-critical; the comment explicitly says reversing it causes unpredictable behavior.
  - Capability tables are static and per-compatible, so unsupported SoC variants need explicit additions here rather than relying on runtime discovery.
- Study notes: this file is mostly policy injection into the generic core. Start with the `denali_dt_data` tables to understand per-platform ECC/OOB assumptions, then trace `probe()` for resource ownership and reset timing.

## `sources/bpf-next/drivers/mtd/nand/raw/denali_pci.c`
- Purpose: PCI frontend for Denali NAND controllers on Intel platforms, providing BAR mapping, fixed clock assumptions, one synthetic chip spanning all banks, and handoff to the shared Denali core.
- Important symbols/config:
  - PCI IDs distinguish `INTEL_CE4100` and `INTEL_MRST`.
  - Uses a single ECC capability table `denali_pci_ecc_caps` with 512-byte steps and strengths 8/15.
  - `denali_pci_probe()` allocates a `denali_controller`, initializes MMIO regions, calls `denali_init()`, then creates one `denali_chip` with `nsels = denali->nbanks`.
  - `dchip->chip.base.ecc.user_conf.flags |= NAND_ECC_MAXIMIZE_STRENGTH` asks the core to favor strongest supported ECC.
- Dependencies/integration:
  - Uses PCI enable/mastering/region management and the shared `denali_*` core APIs.
  - Frontend hardcodes clock rates (`50 MHz` core, `200 MHz` bus) instead of fetching clocks.
- Risks:
  - CE4100 BAR sizing looks suspicious: `mem_base` comes from BAR0 while `mem_len` is taken from BAR1, which is worth checking carefully.
  - All banks are folded into one logical chip object, so bank uniqueness and timing policy are delegated entirely to the core.
- Study notes: this is the simplest Denali frontend. Read it mainly to see how little the frontend must provide: MMIO bases, IRQ, clocks/caps, and a bank list.
