## `sources/bpf-next/drivers/edac/i7300_edac.c`
- Purpose: EDAC PCI driver for Intel 7300/Clarksboro FBDIMM memory controllers; enumerates branch/channel/slot topology and reports global/FBD ECC events.
- Key symbols: `struct i7300_pvt` caches PCI functions 16.{0,1,2} and 21/22.0 plus `mtr`, `mir`, `ambpresent`; `decode_mtr()` derives DIMM size/type/EDAC mode from MTR bitfields; error paths use `FERR_GLOBAL_*`, `FERR_FAT_FBD`, `FERR_NF_FBD`, `RECMEM*`, `NRECMEM*`.
- Dependencies/integration: depends on PCI config-space access and EDAC core APIs (`edac_mc_alloc`, `edac_get_dimm`, `edac_mc_handle_error`, `edac_pci_create_generic_ctl`); registers a `pci_driver`, uses polling via `mci->edac_check`.
- Risks/study notes: corrected-error reporting passes `branch >> 1`, which collapses both branches to 0; `AMBASE` is read into the low 32 bits of a `u64`; DIMM presence is inferred from `MTR` only because `AMBPRESENT` mapping is unclear; topology is sensitive to single-channel vs mirrored/lockstep modes.

## `sources/bpf-next/drivers/edac/i7core_edac.c`
- Purpose: large Nehalem/Lynnfield/Westmere EDAC driver covering DIMM discovery, MCE-based error decode, corrected-error counters, scrub-rate control, and sysfs error injection.
- Key symbols: `struct i7core_dev` groups all PCI functions per socket; `struct i7core_pvt` stores MCR/channel devices, CE counters, injection state, scrub support; PCI descriptor tables (`pci_dev_descr_*`) encode supported non-core/channel functions; `get_dimm_config()`, `i7core_check_error()`, `set_sdram_scrub_rate()` are central paths.
- Dependencies/integration: relies on PCI, DMI, MCE notifier chain, EDAC MC layers, per-socket global list/mutex, and custom sysfs device groups (`inject_addrmatch`, `all_channel_counts`); probe is indirect through X58/QPI-visible devices and then enumerates the full socket set.
- Risks/study notes: single global `probed` means one-shot controller discovery; error injection is powerful and hardware-specific, with some undocumented programming (`MC_CFG_CONTROL = 8`); the bank mask in `i7core_inject_enable_store()` (`0x15LL`) looks suspiciously narrow for a 32-bank field; RDIMM and UDIMM CE accounting use different hardware paths, while fatal/UE location comes from MCE bank 8 decoding.

## `sources/bpf-next/drivers/edac/i82860_edac.c`
- Purpose: older Intel 82860 RDRAM EDAC driver using GBA row-boundary registers and simple CE/UE status registers.
- Key symbols: `struct i82860_error_info` captures `ERRSTS`, `EAP`, `DERRCTL_STS`; `i82860_get_error_info()` handles the CE-overwritten-by-UE race by double-reading status; `i82860_init_csrows()` builds row/page ranges from cumulative `GBA` values.
- Dependencies/integration: straight PCI+EDAC polling driver with one controller assumption; registers `edac_check`, builds a generic PCI EDAC control object, and has fallback initialization if some other driver already touched the device.
- Risks/study notes: `mtype_cap` advertises DDR while populated DIMMs are tagged `MEM_RMBS`; row lookup result is not validated before dereferencing `mci->csrows[row]`; the file explicitly assumes only one controller instance and uses static globals (`mci_pdev`, `i82860_pci`).

## `sources/bpf-next/drivers/edac/i82875p_edac.c`
- Purpose: Intel 82875P/E7210 DDR EDAC driver that reads normal PCI status registers plus hidden MMIO state exposed through “overflow device” function 6.
- Key symbols: `struct i82875p_pvt` stores the overflow PCI device and BAR mapping; `i82875p_setup_overfl_dev()` unhides/scans device 6; `I82875P_DRC`, `I82875P_DRB`, `I82875P_EAP`, `I82875P_ERRSTS` drive topology/error handling.
- Dependencies/integration: PCI driver with manual fallback probing, EDAC `csrow/channel` layering, and polling via `i82875p_check`; `dual_channel_active()` changes geometry and per-channel page accounting.
- Risks/study notes: exposing hidden device 6 by writing config register `0xf4` is BIOS/platform-sensitive; CE/UE race is handled heuristically by re-reading status; row lookup is not range-checked; cleanup behavior depends on whether the device was reached through normal probe or fallback `pci_get_device()` path.

## `sources/bpf-next/drivers/edac/i82975x_edac.c`
- Purpose: Intel 82975X DDR2 EDAC driver using MCHBAR MMIO for row boundaries and extended error-address registers.
- Key symbols: `struct i82975x_error_info` adds `XEAP` for the high address bit and channel selection from `EAP`; `dual_channel_active()` infers symmetric dual-channel mode by comparing per-channel DRBs; `i82975x_init_csrows()` assigns DIMM labels and 128-byte grain.
- Dependencies/integration: PCI+EDAC polling driver; maps `MCHBAR`, checks ECC enable from `DRC_CHxM0`, and clears pending errors on startup.
- Risks/study notes: layer sizing in `edac_mc_alloc()` looks unusual for chip-select vs channel dimensions and is worth verifying against EDAC core expectations; static `i82975x_registered` changes removal behavior depending on fallback init; error address translation is more complex than older hub drivers because `XEAP` and `EAP[0]` participate.

## `sources/bpf-next/drivers/edac/ie31200_edac.c`
- Purpose: Intel E3-1200 family EDAC driver spanning Sandy Bridge through newer client/server host-bridge IDs, with generation-specific MMIO layouts described by `struct res_config`.
- Key symbols: `snb_cfg`, `skl_cfg`, `rpl_s_cfg` define MCHBAR masks, ECC log offsets, DIMM decode fields, and whether CMCI/MCE is used; `ie31200_register_mci()` supports multiple IMCs per one `pci_dev` by creating synthetic `struct device` IDs; `ie31200_get_dimm_config()` decodes MAD DIMM registers into ranks/pages/device width.
- Dependencies/integration: combines PCI config access, MCHBAR MMIO, optional MSR-based ECC log clearing, EDAC MC registration, and MCE decode chain registration for CMCI-capable configs.
- Risks/study notes: `nr_channels` is global rather than per-controller; in the polling path `info.erraddr` is 0 unless an MCE supplied an address, so reported page/offst may be non-informative; DIMMs are marked `EDAC_UNKNOWN` even when controller caps are SECDED; device tables are the ABI boundary here, mapping many PCI IDs directly to register-layout configs.

## `sources/bpf-next/drivers/edac/igen6_edac.c`
- Purpose: Intel client-SoC In-Band ECC driver for Elkhart/Ice/Tiger/Alder/Raptor/Meteor/etc., with address decode logic for hashed interleave and asynchronous error-log draining.
- Key symbols: `struct res_config` abstracts per-generation availability checks, MMIO bases, ECC log address masks, and error-address translation callbacks; `struct igen6_imc` caches decoded geometry; `ecclog_*` functions implement lockless NMI/MCE capture with `gen_pool`, `llist`, `irq_work`, and a worker.
- Dependencies/integration: depends on PCI MCHBAR MMIO, EDAC core, NMI or MCE notifier registration, GHES owner arbitration, and optional debugfs injection in `CONFIG_EDAC_DEBUG`; registers one or more MCs and uses polling only on selected quirks.
- Risks/study notes: failure path `fail4` unconditionally calls `unregister_nmi_handler()` even when the active path used MCE decoding; address decode is multi-stage (`system` -> `memory slice` -> `IMC` -> `channel` -> `sub-channel`) and needs the hash registers to be read consistently; `ERRCMD`/`ERRSTS` bit definitions overlap, so typo-level mistakes can be hard to spot.

## `sources/bpf-next/drivers/edac/imh_base.c`
- Purpose: new Intel IMH-based server EDAC base for Diamond Rapids-class CPUs, built on top of `skx_common` infrastructure rather than a PCI probe driver.
- Key symbols: `struct local_reg` plus `DEFINE_LOCAL_REG` abstract “local package view” MMIO reads executed on a CPU in the target package; discovery code reads Ubox/PUNIT/SCA/HA registers to find MMIO bases, socket IDs, IMC bitmaps, TOLM/TOHM, and 2LM mode; `imh_get_dimm_config()` delegates DIMM parsing to `skx_get_dimm_info()`.
- Dependencies/integration: uses CPU topology, `smp_call_function_single()`, package-local `ioremap()`, `skx_register_mci()`, `skx_mce_check_error`, and ADXL helpers; module init performs platform gating (`ghes`, hypervisor, CPU match) and registers all controllers directly with EDAC.
- Risks/study notes: successful operation requires at least one online CPU per package for local-view reads; memory-controller discovery is split between north/south IMH and a bitmap-defined physical-to-logical mapping via `skx_set_mc_mapping()`; this file only covers DDR-path discovery even though the shared config structure also has HBM-related fields.

## `sources/bpf-next/drivers/edac/layerscape_edac.c`
- Purpose: thin OF/platform wrapper for the Freescale/NXP Layerscape DDR EDAC implementation that lives in shared code.
- Key symbols: `fsl_ddr_mc_err_of_match` matches `fsl,qoriq-memory-controller` and `nxp,imx9-memory-controller` and passes `TYPE_IMX9` through `.data`; `fsl_ddr_mc_err_driver` hooks external `fsl_mc_err_probe/remove`.
- Dependencies/integration: depends almost entirely on `fsl_ddr_edac.h` for real behavior; this file mainly arbitrates with GHES and normalizes `edac_op_state` to polling or interrupt mode before registering the platform driver.
- Risks/study notes: there is no local error decode logic here, so understanding behavior requires reading the shared Freescale driver; invalid module-param states are silently coerced to interrupt mode.

## `sources/bpf-next/drivers/edac/loongson_edac.c`
- Purpose: minimal ACPI platform EDAC driver for a Loongson memory controller that exposes only aggregate correctable-error counters.
- Key symbols: `struct loongson_edac_pvt` stores the MMIO base and last-seen CE count; `read_ecc()` sums four chip-select byte counters from `ECC_CS_COUNT_REG`; `edac_check()` reports only positive deltas as corrected errors.
- Dependencies/integration: one-channel/one-slot `mem_ctl_info`, ACPI match `LOON0010`, platform-resource MMIO mapping via `devm_platform_ioremap_resource()`, polling-only EDAC mode.
- Risks/study notes: `dimm_config_init()` sets `size = -1` and converts it to pages, which yields a bogus huge DIMM size placeholder; no uncorrectable-error path or address localization exists; counter wraparound is not handled beyond ignoring non-positive deltas.

## `sources/bpf-next/drivers/edac/mce_amd.c`
- Purpose: architecture-level AMD/Hygon MCE decoder that prints family/SMCA-specific text and optionally forwards DRAM ECC events to a separately registered EDAC decoder.
- Key symbols: `amd_register_ecc_decoder()`/`amd_unregister_ecc_decoder()` install a callback for ECC-specific handling; `fam_ops` selects legacy-family bank decoders; `decode_smca_error()` handles SMCA bank typing; `amd_decode_mce()` is the notifier entrypoint that prints status, syndrome, IPID, address, and error class.
- Dependencies/integration: early init hook, MCE decode chain registration, MSR reads for SMCA config, topology helpers for node IDs, and optional external decoder callback used by AMD memory-controller drivers.
- Risks/study notes: mostly reporting code, so correctness depends on the family/model and SMCA-bank tables staying aligned with hardware; non-SMCA families 0x17/0x18 explicitly reject in-kernel detailed decoding; pre-SMCA DRAM ECC special handling is concentrated in bank 4 while SMCA uses `UMC`/`UMC_V2` bank types.

## `sources/bpf-next/drivers/edac/mce_amd.h`
- Purpose: shared AMD MCE decode interface/header defining error-code classifiers, message selectors, family decoder ops, and ECC-decoder registration APIs.
- Key symbols: `EC`, `TLB_ERROR`, `MEM_ERROR`, `BUS_ERROR`, `INT_ERROR`; bitfield accessors and message helpers `TT_MSG`, `LL_MSG`, `PP_MSG`, `R4_MSG`; `struct amd_decoder_ops` for per-family bank decode callbacks.
- Dependencies/integration: consumed by `mce_amd.c` and any AMD EDAC code that wants to register `decode_dram_ecc`; depends on `asm/mce.h` and exposes `pp_msgs` for reuse.
- Risks/study notes: macros are fast but loosely typed and assume AMD MCA bit layouts exactly; `R4_MSG` deliberately falls back to `"Wrong R4!"` for out-of-range encodings, which is useful when validating new-family behavior.
