## `sources/bpf-next/drivers/soc/fsl/qbman/qman.c`
- Core QMan software-portal driver: defines portal register layout, ring/management-command data structures, low-level EQCR/DQRR/MR/MC accessors, portal IRQ handling, frame-queue lifecycle APIs, congestion-group APIs, and ID allocator wrappers.
- Important symbols are the ring modes (`qm_eqcr_*`, `qm_dqrr_*`, `qm_mr_*`), packed HW command/result structs, `struct qm_portal`/`struct qman_portal`, portal polling paths (`__poll_portal_fast`, `__poll_portal_slow`), portal creation/destruction, FQ APIs (`qman_create_fq`, `qman_init_fq`, `qman_schedule_fq`, `qman_retire_fq`, `qman_oos_fq`, `qman_shutdown_fq`), and CGR helpers. ARM/ARM64 and non-ARM use different portal register offsets, so binary layout assumptions are arch-sensitive.
- Dependencies are `qman_priv.h`, DPAA cache/barrier helpers (`dpaa_*`), Linux IRQ/workqueue/waitqueue/per-CPU/gen_pool APIs, DMA mapping, and many `soc/fsl/qman.h` types/macros. Integration is via exported symbols used by higher-level DPAA drivers and by portal probe/setup code in `qman_ccsr.c` and `qman_portal.c`.
- Risks/study notes: heavy reliance on CPU affinity, local IRQ disabling, valid-bit ring protocol, and cache-coherent vs stashing behavior; many correctness checks are only under `CONFIG_FSL_DPAA_CHECKING`. Timeouts are busy-wait based. `qman_enqueue()` visibly returns `0` even if no EQCR entry was acquired, so callers cannot distinguish enqueue backpressure from success from this function alone.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_ccsr.c`
- Global QMan CCSR driver: probes the hardware block, detects IP revision, initializes reserved private memories (FQD/PFDR), programs global scheduling/error registers, installs the QMan error IRQ, and seeds gen_pools for FQIDs/pool channels/CGR IDs.
- Key configuration is the large CCSR register map, revision-dependent constants (`QMAN_REV11`..`REV32` via `qman_ip_rev`), memory-programming path (`qm_set_memory`, `qm_init_pfdr`), error decoding (`qman_isr`, `qman_hwerr_txts`, ECIR/EADR helpers), and device-tree reserved-memory setup through `qbman_init_private_mem()`.
- Depends on `qman_priv.h`, genalloc, OF/platform APIs, IRQ APIs, and the shared globals exported to the rest of the QMan stack (`qman_ip_rev`, `qm_channel_pool1`, `qm_channel_caam`, allocator pools, cleanup state). Integration role is “global hardware before portal instances.”
- Risks/study notes: private memory re-init is intentionally conservative and marks `__qman_requires_cleanup` if BARs were already programmed, which affects later portal cleanup logic. Error logging decodes ECC metadata from register tables and disables some noisy errors permanently (`QMAN_ERRS_TO_DISABLE`). The SDQCR pool-mask loop uses `cgrid_num` as the bound, which is visible but unusual because pool channel count is tracked separately.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_portal.c`
- Per-portal platform driver: maps CE/CI portal windows, assigns portals to CPUs, creates affine portals through `qman_create_affine_portal()`, sets interrupt routing, manages CPU hotplug affinity updates, and performs one-time cleanup of stale frame queues after kexec-style reuse.
- Important symbols are `qman_dma_portal`, `portal_cpus`, `qman_lock`, `portal_set_cpu()`, `init_pcfg()`, CPU hotplug callbacks, and `qman_portal_probe()`. Build-time flags `CONFIG_FSL_DPA_PIRQ_SLOW` and `CONFIG_FSL_DPA_PIRQ_FAST` decide which portal IRQ sources run interrupt-driven versus poll-driven.
- Depends on `qman_priv.h`, OF/platform resource mapping, DMA mask setup, IRQ affinity, optional PAMU/IOMMU stashing configuration, and shared portal/global state from `qman.c` and `qman_ccsr.c`.
- Risks/study notes: CPU assignment is first-free in `portal_cpus`, not topology-aware. Cleanup after reused hardware is potentially expensive because it walks all FQIDs and calls `qman_shutdown_fq()` once all portals are probed. `__qman_portals_probed` mixes “all portals assigned” and “probe failed” state in one integer sentinel.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_priv.h`
- Internal QMan private header tying the implementation together: declares query result structs, congestion-group bitset helpers, portal configuration struct, revision constants, allocator globals, and internal function prototypes/macros shared across the QMan `.c` files.
- Important definitions are `struct qm_mcr_querywq`, `struct qm_mcr_querycongestion`, `struct qm_mcr_querycgr`, `struct qman_cgrs`, `struct qm_portal_config`, revision macros (`QMAN_REV*`), SDQCR/VDQCR bit encodings, and exported internal globals like `affine_portals` and `qman_dma_portal`.
- Dependencies are `dpaa_sys.h`, public QMan UAPI-ish kernel header `soc/fsl/qman.h`, DMA/IOMMU APIs, and optional PAMU stash support. Integration role is purely internal ABI glue: it defines the structs/macros the C files must agree on exactly.
- Risks/study notes: many helpers encode hardware bit layouts directly, so any mismatch with actual silicon documentation would corrupt portal behavior. `CGR_NUM` is derived from a struct size, which is compact but makes the bitset ABI depend on that underlying packed layout.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test.c`
- Tiny test-module entry point that conditionally runs QMan self-tests at module init and does nothing on exit.
- Important configuration is compile-time only: `CONFIG_FSL_QMAN_TEST_STASH` gates `qman_test_stash()`, and `CONFIG_FSL_QMAN_TEST_API` gates `qman_test_api()`. `MODULE_*` metadata marks it as a dual BSD/GPL test module.
- Depends only on `qman_test.h` and the concrete test implementations. Integration role is to provide an opt-in kernel module that executes tests immediately when loaded.
- Risks/study notes: no runtime parameterization, isolation, or cleanup orchestration here; failures abort the loop but there is no per-test recovery.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test.h`
- Minimal internal test header: exposes the two QMan test entry points and pulls in the private QMan implementation interface.
- Important symbols are just `qman_test_stash()` and `qman_test_api()`.
- Depends on `qman_priv.h`, so tests are intentionally white-box and coupled to internal driver types rather than only public APIs.
- Study note: because this includes the private header, tests can exercise internals but are more brittle against internal refactors.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test_api.c`
- Functional API test for frame-queue lifecycle and enqueue/dequeue behavior: creates a local FQ, initializes it parked, tests volatile dequeue in full and partial modes, schedules normal dequeue, retires/OOSes the FQ, and validates dequeued frame descriptors against an incrementing synthetic pattern.
- Important symbols/config are `FQ_FLAGS`, `NUM_ENQUEUES`, `NUM_PARTIAL`, `VDQCR_FLAGS`, callbacks `cb_dqrr`/`cb_ern`/`cb_fqs`, and descriptor helpers `fd_init`, `fd_inc`, `fd_neq`. The test uses a single static `qman_fq` with callback wiring and a waitqueue for completion.
- Depends on the exported QMan API from `qman.c` plus `qm_fd_*` helpers/macros. Integration role is regression coverage for common SW-facing FQ operations and MR/DQRR callback paths.
- Risks/study notes: uses global static state (`fd`, `fd_dq`, completion flags), so it is not re-entrant or parallel-safe. `cb_ern()` is explicitly unimplemented and treats any ERN as a test failure.

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test_stash.c`
- Stress-style stash/cache test: builds a ring of per-CPU “hot potato” handlers, each with stashed RX FQ state and a TX FQ, and repeatedly forwards a DMA-mapped frame across CPUs while validating and transforming the frame payload with LFSR-derived XOR mixers.
- Important symbols are `HP_PER_CPU`, `HP_LOOPS`, `HP_NUM_WORDS`, `struct hp_handler`, `struct hp_cpu`, staged init (`create_per_cpu_handlers`, `init_phase2`, `init_phase3`), `special_handler`, and the dequeue callbacks `normal_dqrr`/`special_dqrr`. Stashing is configured through `QM_FQCTRL_CTXASTASHING` plus `qm_fqd_set_stashing()`.
- Depends on QMan FQ APIs, per-CPU and SMP call helpers, slab cache allocation, DMA mapping via `qman_dma_portal`, and waitqueues/kthreads. Integration role is deeper validation of portal stashing behavior and cross-CPU cache effects.
- Risks/study notes: tightly coupled to CPU availability and affinity; skips on single-CPU systems. Error handling is mostly `WARN_ON`-driven and may leak partial setup on early failure. The test assumes portal DMA mapping via the shared `qman_dma_portal` is available and correct.

## `sources/bpf-next/drivers/soc/fsl/qe/Kconfig`
- Build configuration for the Freescale QUICC Engine subsystem and related protocol blocks.
- Important options are `QUICC_ENGINE` as the umbrella feature, helper bools `UCC_SLOW`/`UCC_FAST`/`UCC`, and feature drivers `CPM_TSA`, `CPM_QMC`, `QE_TDM`, and `QE_USB`. Dependencies center on `OF`, `HAS_IOMEM`, PPC/ARM targets, and selected QE consumers.
- Integration role is enabling the QE support stack and indirectly controlling which objects in `drivers/soc/fsl/qe/Makefile` are built.
- Study note: several symbols are invisible helper bools with `default y if ...`, so final build composition depends on other subsystem configs more than direct user selection.

## `sources/bpf-next/drivers/soc/fsl/qe/Makefile`
- QE build manifest mapping Kconfig selections to object files.
- Important mappings: base QE support is `qe.o qe_common.o qe_ic.o qe_io.o` under `CONFIG_QUICC_ENGINE`; feature objects like `tsa.o`, `qmc.o`, `ucc*.o`, `qe_tdm.o`, `usb.o`, `gpio.o`, and `qe_ports_ic.o` are conditionally included.
- Depends directly on the Kconfig symbols from the same directory. Integration role is the final object composition boundary for this subsystem.
- Study note: `qe_common.o` is built either for `CONFIG_QUICC_ENGINE` or `CONFIG_CPM`, so common MURAM code is shared beyond pure QE builds.

## `sources/bpf-next/drivers/soc/fsl/qe/gpio.c`
- GPIO driver for QE parallel I/O banks, plus a small exported pin-mux helper layer (`qe_pin_*`) that lets other drivers temporarily claim a GPIO-backed QE pin and switch it between GPIO mode and firmware-configured dedicated mode.
- Important symbols are `struct qe_gpio_chip`, shadow register `cpdata`, saved hardware config in `saved_regs`, GPIO ops (`qe_gpio_get`, `qe_gpio_set`, `qe_gpio_set_multiple`, direction setters), and the exported pin API (`qe_pin_request`, `qe_pin_free`, `qe_pin_set_dedicated`, `qe_pin_set_gpio`).
- Depends on the generic GPIO framework, OF platform mapping, QE PIO register definitions in `soc/fsl/qe/qe.h`, and `__par_io_config_pin()` from `qe_io.c`. Integration role is both a gpiochip provider and a lightweight QE pinctrl surrogate.
- Risks/study notes: `qe_pin_request()` explicitly relies on gpiochip internals and `gc->base` arithmetic instead of a formal pinctrl API. State restore only preserves a subset of bank registers captured at probe time, so it assumes firmware-initialized dedicated-function settings are the desired restore target.

## `sources/bpf-next/drivers/soc/fsl/qe/qe.c`
- Core QE global support: discovers and maps the QE block, issues QE commands, resets the engine, initializes MURAM/SDMA/SNUM state, provides BRG clock programming, parses QE clock source strings, uploads QE firmware/microcode, and exposes firmware metadata.
- Important symbols are global `qe_immr`, command path `qe_issue_cmd()`, reset flow `qe_reset()`, BRG support `qe_get_brg_clk()`/`qe_setbrg()`, SNUM allocation (`qe_snums_init`, `qe_get_snum`, `qe_put_snum`), SDMA setup, firmware upload/validation (`qe_upload_firmware`, `qe_upload_microcode`), and firmware info discovery from DT.
- Depends on OF/platform infrastructure, QE register definitions from `soc/fsl/qe/*`, CRC32, polling helpers, and MURAM helpers from `qe_common.c`. Integration role is the shared control plane used by multiple QE peripheral drivers.
- Risks/study notes: `qe_issue_cmd()` returns boolean-like success (`ret == 0`) rather than a normal errno, so callers must know that convention. Firmware CRC/length validation is strict and only format version 1 is accepted. Several behaviors are DT-driven fallback paths for legacy bindings, which makes compatibility logic part of the functional surface.

## `sources/bpf-next/drivers/soc/fsl/qe/qe_common.c`
- Common CPM/QE MURAM allocator: discovers the MURAM DT node, builds a gen_pool over its address ranges, maps it, and provides raw and devm-managed allocation/free helpers plus address/offset/DMA conversions.
- Important symbols are `muram_pool`, `muram_vbase`, `muram_pbase`, allocation helpers (`cpm_muram_alloc`, `cpm_muram_alloc_fixed`, `devm_*` variants), and conversion helpers (`cpm_muram_addr`, `cpm_muram_offset`, `cpm_muram_dma`). The allocator tracks active blocks in `muram_block_list`.
- Depends on OF address translation, genalloc, devres, and MMIO helpers. Integration role is shared on-chip RAM management for QE/CPM clients.
- Risks/study notes: bookkeeping is external to gen_pool and keyed by start offset, so corruption of `muram_block_list` would break frees. Zeroing is done immediately after allocation with `memset_io`, which is functional but can be costly for large regions.

## `sources/bpf-next/drivers/soc/fsl/qe/qe_ic.c`
- Driver for the QE interrupt controller: creates an IRQ domain for 64 QE internal sources, programs/reads the QEIC registers, masks/unmasks specific sources, and cascades either one muxed parent IRQ or separate high/low parent IRQs into Linux IRQ handling.
- Important symbols are `struct qe_ic`, the per-source metadata table `qe_ic_info[]`, irq chip ops `qe_ic_unmask_irq`/`qe_ic_mask_irq`, domain ops, and cascade handlers (`qe_ic_cascade_low`, `qe_ic_cascade_high`, `qe_ic_cascade_muxed_mpic`).
- Depends on OF IRQ/domain/platform APIs and QE register layout constants. Integration role is translating QE internal interrupt vectors into Linux virqs for downstream QE peripherals.
- Risks/study notes: only sources present in `qe_ic_info[]` are mappable; reserved entries are rejected. The mask path relies on a memory barrier to reduce spurious interrupts after register writes, which signals hardware ordering sensitivity.

## `sources/bpf-next/drivers/soc/fsl/qe/qe_io.c`
- Low-level QE parallel I/O configuration layer: maps the parallel I/O block, configures per-pin direction/assignment/open-drain state, writes output data, and applies device-tree `pio-map` tables.
- Important symbols are `par_io_init()`, `__par_io_config_pin()`, `par_io_config_pin()`, `par_io_data_set()`, and `par_io_of_config()`. The core helper writes `cpodr`, `cpdir*`, and `cppar*` bitfields directly based on port/pin numbering.
- Depends on QE PIO register definitions and OF resource/property APIs. Integration role is shared support for QE GPIO and other QE clients that need fixed-function PIO setup.
- Risks/study notes: `has_irq` is accepted throughout but unused in the visible implementation. The mapping logic is bit-arithmetic heavy and split across first/second halves of each port, so off-by-one mistakes would be hard to diagnose.

## `sources/bpf-next/drivers/soc/fsl/qe/qe_ports_ic.c`
- Small interrupt-controller driver for QE I/O port interrupts, added as a separate chained IRQ domain with 32 lines.
- Important symbols are register offsets `CEPIER`/`CEPIMR`/`CEPICR`, `struct qepic_data`, irq chip ops (`qepic_mask`, `qepic_unmask`, `qepic_end`, `qepic_set_type`), the cascade handler, and `qepic_probe()`.
- Depends on the generic IRQ/irqdomain/platform framework and MMIO bit helpers. Integration role is narrower than `qe_ic.c`: it handles QE port interrupt events specifically.
- Risks/study notes: supports only falling-edge vs “both/none” sense configuration in the visible code. `qepic_cascade()` unconditionally passes the result of `qepic_get_irq()` to `generic_handle_irq()`, so a `-1` return path would be worth auditing in surrounding kernel IRQ semantics.

## `sources/bpf-next/drivers/soc/fsl/qe/qe_tdm.c`
- QE TDM helper layer: parses TDM-specific DT properties into `ucc_tdm`/`ucc_tdm_info` state and programs SI RAM / SI mode registers for QE UCC TDM channels.
- Important symbols are `ucc_of_parse_tdm()`, `ucc_tdm_init()`, and helpers `set_tdm_framer()` and `set_si_param()`. Key DT-driven config includes sync clock sources, TX/RX timeslot masks, `fsl,tdm-id`, optional internal loopback, framer type (`e1`/`t1`), and `fsl,siram-entry-id`.
- Depends on QE clock-source parsing from `qe.c`, QE SI/UCC register macros from `soc/fsl/qe/qe_tdm.h`, and OF property APIs. Integration role is support code for TDM-capable UCC drivers rather than a standalone device.
- Risks/study notes: supported framer types are only `"e1"` and `"t1"`, and most property parse failures are fatal. SI RAM programming assumes fixed table layouts (`* 32` and `+ 0x200` offsets) and explicit port switch cases 0..3, so hardware variant differences would need separate handling.
