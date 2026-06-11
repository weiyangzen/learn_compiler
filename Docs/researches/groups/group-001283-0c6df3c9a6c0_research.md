## `sources/bpf-next/drivers/edac/skx_base.c`
- Purpose: Skylake Xeon EDAC front-end. It discovers socket/IMC/channel PCI functions, registers `mem_ctl_info` instances, installs MCE decode callbacks, and performs address decode for native DDR4/NVDIMM error reporting.
- Important symbols/config: `skx_cfg` describes the Skylake resource layout; `skx_all_munits[]` is the PCI device manifest; `get_all_munits()` binds discovered devices into `struct skx_dev`; decode pipeline is `skx_sad_decode()` -> `skx_tad_decode()` -> `skx_rir_decode()` -> `skx_mad_decode()`. `skx_init()` gates on `ghes_get_devices()`, existing EDAC owner, hypervisor presence, and `x86_match_cpu(skx_cpuids)`.
- Dependencies/integration: relies heavily on helpers exported by `skx_common.c`/`.h` (`skx_get_hi_lo`, `skx_get_all_bus_mappings`, `skx_register_mci`, `skx_set_decode`, `skx_remove`, `skx_adxl_get`). Integrates with PCI config space, x86 MCE notifier chain, EDAC core, and optional ADXL firmware decoding for NVDIMM/2LM cases.
- Risks: decode logic is register-layout-specific and sensitive to interleave/mod3 rules; `SAD` “remote” restart handling only tolerates one remote hop; DIMM ECC enable check rejects populated IMCs without ECC; NVDIMM presence changes decode selection and can disable native decode if ADXL succeeds.
- Study notes: focus on the sequence of address transformations and the meaning of `mcroute`; `skx_show_retry_rd_err_log()` is useful for understanding supplemental retry/corrected-error telemetry.

## `sources/bpf-next/drivers/edac/skx_common.c`
- Purpose: shared EDAC support library for `skx_edac` and newer Intel server EDAC drivers. It centralizes bus mapping, DIMM/NVDIMM enumeration, ADXL firmware decoding, MCE handling, debugfs injection, and teardown.
- Important symbols/config: global decode state is `driver_decode` plus `skx_show_retry_rd_err_log`; ADXL setup is `skx_adxl_get()/put()` with `component_indices[]` and `adxl_nm_bitmap`; `skx_get_all_bus_mappings()` builds `dev_edac_list`; `skx_register_mci()` allocates/registers EDAC controllers; `skx_mce_check_error()` is the main MCE notifier implementation.
- Dependencies/integration: binds EDAC core, PCI enumeration, ACPI NFIT/DMI for NVDIMM sizing, ACPI ADXL DSM via `linux/adxl.h`, x86 MCE, NUMA/topology, and UV-system special handling. Exported symbols are intended to be reused by multiple Intel EDAC modules.
- Risks: extensive hidden global state (`dev_edac_list`, decode callbacks, TOLM/TOHM, ADXL buffers) means ordering matters; ADXL and native decode can disagree, especially for 2LM/GNR, and the code has explicit correction logic for one such case; cleanup must pair all PCI refs and EDAC allocations correctly.
- Study notes: `skx_mce_output_error()` shows the final EDAC-visible message format; `skx_get_dimm_info()` and `skx_get_nvdimm_info()` are the key population routines; `CONFIG_EDAC_DEBUG` adds synthetic decode injection through debugfs.

## `sources/bpf-next/drivers/edac/skx_common.h`
- Purpose: shared ABI/header for Skylake and Intel 10nm server EDAC drivers. It defines common constants, data structures, resource-description schema, and exported helper prototypes.
- Important symbols/config: `struct skx_dev` is the top-level per-socket container with flexible-array `imc[]`; `struct res_config` abstracts per-platform topology and register layout; `struct decoded_addr` is the cross-stage error decode record; `GET_BITFIELD`, `IS_DIMM_PRESENT`, `MCACOD_*`, and `enum error_source` encode recurring bitfield and MCE semantics.
- Dependencies/integration: this header bridges platform-specific front-ends (`skx_base.c`, future i10nm/spr/gnr/imh code) to the shared library in `skx_common.c`, and to EDAC/MCE kernel types.
- Risks: `struct res_config` is a dense union mixing PCI-based and MMIO-based controller descriptions; misuse of type-specific fields would be easy. Array sizing (`NUM_CHANNELS`, `NUM_DIMMS`) is compile-time max-based, so code must respect per-controller runtime counts.
- Study notes: read this first to understand naming: physical MC index vs logical MC index (`mc_mapping`), 1LM vs 2LM, and how `decoded_addr` accumulates progressively richer location data.

## `sources/bpf-next/drivers/edac/synopsys_edac.c`
- Purpose: Synopsys/Xilinx DDR ECC platform driver covering Zynq, ZynqMP, and generic Synopsys DDRC variants, with both polling and interrupt-driven EDAC modes plus optional debug poison injection.
- Important symbols/config: per-platform behavior is selected by `struct synps_platform_data` and `synps_edac_match[]`; error collection paths are `zynq_get_error_info()` and `zynqmp_get_error_info()`; probe path is `mc_probe()` -> `mc_init()` -> `setup_irq()`/polling. `quirks` flags (`DDR_ECC_INTR_SUPPORT`, `DDR_ECC_DATA_POISON_SUPPORT`, `DDR_ECC_INTR_SELF_CLEAR`) materially change register handling.
- Dependencies/integration: integrates with OF/platform bus, MMIO controller registers, EDAC core, IRQs, and optional `CONFIG_EDAC_DEBUG` sysfs/debug support for poison-address mapping derived from ADDRMAP registers.
- Risks: register layouts and semantics differ significantly between Zynq and ZynqMP/Synopsys; several flows depend on quirk flags being correct. `get_ecc_state()` both validates ECC mode and clears stale counters/status, so misreads alter device state during probe.
- Study notes: the address-map helpers under `CONFIG_EDAC_DEBUG` are the most architecture-specific logic; `handle_error()` shows what details are surfaced to EDAC for CE vs UE.

## `sources/bpf-next/drivers/edac/thunderx_edac.c`
- Purpose: multi-function EDAC module for Cavium ThunderX covering memory controllers (`LMC`), OCX interconnect, and L2 cache blocks (`TAD/CBC/MCI`) with MSI-X interrupts and optional debugfs-based fault injection.
- Important symbols/config: repeated error decoding pattern uses `struct error_descr` plus `decode_register()`. Major probe/remove pairs are `thunderx_lmc_probe/remove`, `thunderx_ocx_probe/remove`, and `thunderx_l2c_probe/remove`; module init registers all three PCI drivers. LMC address reconstruction is in `thunderx_faddr_to_phys()`.
- Dependencies/integration: PCI + MSI-X heavy; EDAC core uses both `mem_ctl_info` and `edac_device_ctl_info` depending on block type. Debug/test paths rely on debugfs, `stop_machine()`, explicit cache maintenance instructions, and ThunderX-specific system instructions.
- Risks: ring-buffered ISR/threaded-ISR handoff is lockless and assumes bounded interrupt volume; address reconstruction depends on several topology bits (`xbits`, bank XOR, L2 aliasing) read from hardware and can be wrong if layout assumptions drift. Debug injection is invasive and architecture-specific.
- Study notes: treat this as three drivers in one file. LMC is the closest to classic memory EDAC; OCX/L2C use EDAC device reporting for interconnect/cache ECC and protocol faults rather than DIMM-oriented reporting.

## `sources/bpf-next/drivers/edac/ti_edac.c`
- Purpose: TI EMIF DDR2/DDR3 ECC platform driver for DRA7 and Keystone/K2 families. It configures a single EDAC memory controller, derives DIMM geometry from EMIF registers, and reports ECC interrupts.
- Important symbols/config: `ti_edac_setup_dimm()` interprets `EMIF_SDRAM_CONFIG` differently for DRA7 vs K2; `ti_edac_isr()` reports 1-bit, 2-bit, and write ECC faults; OF match data selects `EMIF_TYPE_DRA7` vs `EMIF_TYPE_K2`.
- Dependencies/integration: uses OF/platform resources, MMIO EMIF registers, IRQs, and EDAC core. `_emif_get_id()` enumerates matching DT nodes to assign deterministic controller IDs based on translated base addresses.
- Risks: DIMM size/type inference is tightly bound to SoC-specific SDRAM configuration bit layouts; `memsize = 1 << bits` assumes `bits` stays in safe range and encodes total bytes directly. Error reporting carries very limited location detail beyond logged address.
- Study notes: compact driver, good for understanding a straightforward platform EDAC pattern: map regs, allocate `mci`, derive geometry, request IRQ, enable ECC thresholds/interrupts.

## `sources/bpf-next/drivers/edac/versal_edac.c`
- Purpose: Xilinx/AMD Versal DDRMC EDAC platform driver. It consumes DDRMC ECC status plus NOC address-decoder state to report CE/UE events and supports debugfs-based poison injection.
- Important symbols/config: main flow is `mc_probe()` -> `mc_init()` -> `xlnx_register_event()` -> `enable_intr()`. Error extraction is `get_error_info()` plus `get_ce_error_info()`/`get_ue_error_info()`, and physical address reconstruction is `convert_to_physical()`. `PCSR_UNLOCK_VAL`/`PCSR_LOCK_VAL` are required for status/interrupt writes.
- Dependencies/integration: integrates with Versal firmware event manager (`xlnx_register_event`), platform MMIO resources `"base"` and `"noc"`, EDAC core, and optional debugfs injection logic that programs ECC flip registers and NOC ADEC match registers.
- Risks: correctness depends on decoded row/col/bank/group/rank/channel bit maps from NOC ADEC registers; several register-offset definitions for ECCR1 CE/UE fields are close and deserve scrutiny when validating against hardware docs. Callback flow is firmware-driven rather than a local IRQ handler.
- Study notes: compare its address-map setup with `synopsys_edac.c`; both build physical addresses from controller-specific decoder registers, but Versal also has firmware-mediated event delivery.

## `sources/bpf-next/drivers/edac/versalnet_edac.c`
- Purpose: AMD Versal NET DDRMC5 EDAC driver that receives error telemetry over RPMsg from an R5 remote processor, queries DDR configuration via MCDI/CDX protocol, registers up to 8 EDAC MC instances, and escalates UE pages to `memory_failure()`.
- Important symbols/config: `struct mc_priv` holds global shared state for all controllers plus RPMsg/MCDI handles; `setup_mcdi()` populates per-controller `adec[]`; `rpmsg_cb()` is the central message parser and distinguishes MCDI responses from error payloads; `init_one_mc()` creates a synthetic device and `mem_ctl_info` per enabled controller.
- Dependencies/integration: depends on remoteproc boot/shutdown, RPMsg endpoint creation, `cdx_mcdi` RPC transport, RAS non-standard event logging, EDAC core, and optional page poisoning via `memory_failure()`. It is not reading DDRMC registers directly; firmware supplies register snapshots.
- Risks: `mc_priv` is shared across all controllers, but `priv->dwidth` is a single field overwritten during `init_one_mc()`, so address conversion for mixed-width controllers would be suspect. Message reassembly uses global `part_len`/`regs[]` state and assumes serialized delivery. `driver_data` is stored in a global RPMsg ID table entry, so multiple instances would not isolate state.
- Study notes: this is architecturally different from other EDAC drivers: transport/protocol handling is as important as ECC decoding. `convert_to_physical()` is the key study target for MC5 decoder semantics.

## `sources/bpf-next/drivers/edac/wq.c`
- Purpose: tiny EDAC-internal ordered workqueue wrapper used by polling-style EDAC components.
- Important symbols/config: `wq` is a global ordered reclaimable workqueue named `"edac-poller"`; exported helpers are `edac_queue_work()`, `edac_mod_work()`, `edac_stop_work()`, `edac_workqueue_setup()`, and `edac_workqueue_teardown()`.
- Dependencies/integration: wraps generic kernel workqueue APIs and is intended for use by other EDAC modules through `edac_module.h`.
- Risks: single global ordered queue serializes all EDAC delayed work, which simplifies ordering but can become a bottleneck. `edac_stop_work()` always flushes the entire queue after canceling one work item.
- Study notes: this file is infrastructure, not hardware-facing logic.

## `sources/bpf-next/drivers/edac/x38_edac.c`
- Purpose: Intel X38 memory hub EDAC PCI driver. It maps the MCHBAR MMIO window, discovers DRAM rank boundaries, polls chipset error registers, and reports CE/UE events.
- Important symbols/config: core registers are `X38_ERRSTS`, `X38_C0/C1ECCERRLOG`, `X38_C0/C1DRB`, `X38_TOM`, and `X38_MCHBAR_*`; polling callback is `x38_check()`. `how_many_channel()` inspects `CAPID0` dual-channel disable state; `x38_is_stacked()` and `drb_to_nr_pages()` derive memory layout from DRB/TOM.
- Dependencies/integration: PCI driver using EDAC polling mode (`edac_check`) rather than IRQ/MCE. Uses MMIO mapping through MCHBAR and the EDAC core’s classic csrow/channel model.
- Risks: error capture is explicitly non-atomic; `x38_get_and_clear_error_info()` compensates for CE being overwritten by UE, but races remain inherent. `pvt_info` stores an MMIO pointer directly rather than a typed private struct, which is unusual and brittle.
- Study notes: useful example of older chipset EDAC style: register polling, rank-boundary-based capacity discovery, and sparse error detail with syndrome/rank extraction only.
