## `sources/bpf-next/include/drm/gud.h`
USB display-protocol ABI header for Generic USB Display devices: it defines packed, little-endian request/response structs (`gud_display_descriptor_req`, `gud_display_mode_req`, `gud_set_buffer_req`, `gud_state_req`), property IDs, pixel formats, connector/status enums, and control request numbers. It depends on kernel integer types and implicit bit macros, and integrates between DRM host code and device firmware over USB control/bulk transfers; main risks are strict wire-layout/endian requirements, flexible-array packing, `FULL_UPDATE` being incompatible with compression, and standalone include fragility because `BIT()` is used without a local bits header.

## `sources/bpf-next/include/drm/intel/display_member.h`
Small compile-time layout guard for the split Intel display stack: `__intel_generic_device` models the relative placement of `struct drm_device` and `struct intel_display *`, and `INTEL_DISPLAY_MEMBER_STATIC_ASSERT()` checks that parent driver structs keep the same offset delta. It depends on `offsetof`, `static_assert`, `__stringify`, and `drm_device.h`, and its integration role is enabling display code to recover `intel_display` from different parent device types without including their full definitions; the risk is intentional ABI-by-layout coupling, so any parent struct drift becomes a build break.

## `sources/bpf-next/include/drm/intel/display_parent_interface.h`
This is the main internal vtable contract from the parent Intel GPU driver to the display subdriver, grouping many service families (`bo`, `dpt`, `dsb`, `frontbuffer`, `hdcp`, `rpm`, `stolen`, etc.) plus a few generic callbacks. It depends mostly on forward declarations and DRM/core kernel types, and integrates as the service surface passed into display probe/init; key risk is version skew and partial initialization, since most pointers are mandatory and only explicitly marked callbacks are optional/NULL-checked.

## `sources/bpf-next/include/drm/intel/i915_component.h`
Defines cross-component IDs in `enum i915_component_type` and an `i915_audio_component` that extends `drm_audio_component` with per-port sample-rate state. Dependency surface is small (`drm_audio_component.h`), and the integration role is direct communication between i915 and companion drivers such as HDA; the main study note is the manual contract that `MAX_PORTS` must stay synchronized with `I915_MAX_PORTS`, which is a maintenance risk.

## `sources/bpf-next/include/drm/intel/i915_drm.h`
Legacy low-level Intel graphics header exposing IPS helper prototypes and PCI config-space/stolen-memory register definitions (`SNB_GMCH_CTRL`, `I830_GMCH_CTRL`, `INTEL_BSM`, TSEG bits, etc.). It depends on base Linux types plus an externally defined `intel_graphics_stolen_res`, and integrates into early platform probing and stolen-memory sizing; the main risk is generation-specific mask/shift reuse, where a wrong register family yields incorrect aperture or stolen-memory calculations.

## `sources/bpf-next/include/drm/intel/i915_gsc_proxy_mei_interface.h`
Component interface between i915 and an MEI-backed GSC proxy service: `i915_gsc_proxy_component_ops` exposes `send`/`recv`, and `i915_gsc_proxy_component` binds those ops to a `mei_dev`. It depends only on `struct device`, `struct module`, and Linux types, and its integration role is transport delegation rather than protocol definition; the main risk is that message framing, size validation, and module lifetime are left to the users of this minimal transport API.

## `sources/bpf-next/include/drm/intel/i915_hdcp_interface.h`
Large HDCP firmware interface header defining port/protocol enums, per-port session state (`hdcp_port_data`), provider ops (`i915_hdcp_ops`), arbiter state, firmware status codes, command IDs, and many packed HECI message structs. It depends on `drm_hdcp.h`, device/mutex types, and numerous HDCP wire-size constants, and integrates as the ABI between i915 and either MEI/GSC HDCP service implementations; major risks are strict packed-wire compatibility, mixed endianness (`__be16 k` inside otherwise LE-oriented packets), and subtle session-sequencing/state-machine errors (`seq_num_m`, repeater flows, enable/close ordering).

## `sources/bpf-next/include/drm/intel/i915_pxp_tee_interface.h`
TEE-facing secure-content/PXP component API with `send`, `recv`, and `gsc_command` scatterlist transport ops, wrapped by a mutex-protected `i915_pxp_component`. Dependencies are minimal (`device`, `module`, `scatterlist`, `mutex`), and the integration role is bridging i915 to trusted-execution services; risks are timeout semantics being opaque here, SG ownership/length correctness, and the fact that the header defines transport but not higher-level message validation.

## `sources/bpf-next/include/drm/intel/intel-gtt.h`
Public GMCH/GTT control API shared by `intel-gtt.ko` and i915: probe/remove, GTT enable/flush, single-page and SG insertion, clear/read helpers, and a few AGP-related flags. It depends on PCI/AGP/scatter-gather types and integrates at the lowest layer of aperture programming; study focus should be on lifecycle (`probe` -> `enable` -> insert/flush -> remove`) and the risk that misuse of global GTT state or flags can corrupt system-visible mappings.

## `sources/bpf-next/include/drm/intel/intel_gmd_interrupt_regs.h`
Register-definition header for multiple Intel interrupt domains, mixing legacy i915 interrupt bits with GEN8 master IRQ, GEN11 GU misc, SCPD0, and Valleyview display interrupt registers. It depends on external register macros like `_MMIO`, `I915_IRQ_REGS`, and `VLV_DISPLAY_BASE`, and integrates as a constants layer for ISR/IMR/IER code; the main risk is cross-generation name reuse on identical bit positions, so consumers must pick symbols by platform block, not by bit number alone.

## `sources/bpf-next/include/drm/intel/intel_gmd_misc_regs.h`
Small misc register header containing `DISP_ARB_CTL` and `INSTPM` plus a few related bit definitions for FBC, swizzling, ordering, TLB invalidation, and power gating. It depends on `_MMIO` and `REG_BIT`, and integrates into low-level display/GT programming paths; the risk is hardware-sensitive side effects, especially around ordering and invalidate bits that are easy to set in the wrong context.

## `sources/bpf-next/include/drm/intel/intel_lb_mei_interface.h`
Late-binding firmware upload interface: it defines the persistence flag, payload type enum, detailed firmware status enum, and a single `push_payload` op in `intel_lb_component_ops`. It depends on Linux bits/types and integrates between kernel code and an MEI-authenticated firmware service; notable risk is return-value interpretation because transport failures are negative, while firmware failures are positive status codes, and the comment references `%INTEL_LB_FLAGS_IS_PERSISTENT` although the visible macro is `INTEL_LB_FLAG_IS_PERSISTENT`.

## `sources/bpf-next/include/drm/intel/intel_lpe_audio.h`
Platform-data header for Intel HDMI LPE audio, with per-port ELD storage/config (`intel_hdmi_lpe_audio_port_pdata`) and aggregate pdata including a callback and spinlock. It depends on basic types and `spinlock_t`, and integrates as board/platform glue between display and low-power audio drivers; risks are the fixed 3-port B/C/D assumption and shared mutable pdata that must be protected by `lpe_audio_slock`.

## `sources/bpf-next/include/drm/intel/intel_pcode_regs.h`
Extensive PCODE mailbox constant header defining mailbox register layout, error/status codes, many command IDs/subcommands, and helper field-prep macros for CDCLK, SAGV, power, TCCOLD, and related flows. It depends on `_MMIO` plus `REG_*` helpers and integrates into firmware mailbox transactions across many Intel generations; the main risk is that command meaning and error-code interpretation are generation-dependent, so these constants are only safe when paired with correct platform logic.

## `sources/bpf-next/include/drm/intel/pciids.h`
Massive macro catalog of Intel PCI device IDs grouped by platform/GT, with kernel-only helpers like `INTEL_PCI_DEVICE` and `INTEL_VGA_DEVICE` to build match tables. It has almost no code dependency beyond PCI macros, and its integration role is device discovery/probe matching; the main risk is manual maintenance of a huge externally visible ID inventory, where typos, missing IDs, or grouping mistakes silently affect driver binding.

## `sources/bpf-next/include/drm/intel/pick.h`
Utility macros for picking register offsets: `_PICK_EVEN` computes evenly spaced sequences, `_PICK_EVEN_2RANGES` handles two spaced ranges with a constexpr split point, and `_PICK` indexes a literal array for irregular cases. It depends on compile-time helpers such as `BUILD_BUG_ON_ZERO` and `__is_constexpr`, and integrates into MMIO address macro construction; study note is that `_PICK_EVEN` is preferred for constant-foldability/readability, while `_PICK` is more general but less structured.

## `sources/bpf-next/include/drm/intel/reg_bits.h`
Compatibility wrapper layer over kernel bitfield helpers: fixed-width `REG_GENMASK*`, `REG_BIT*`, `REG_FIELD_PREP*`, `REG_FIELD_GET*`, `REG_FIELD_MAX`, plus masked-write helpers. It depends on `linux/bitfield.h` and `linux/bits.h`, and integrates as the canonical Intel register-field composition API; risk is intentional strictness, since bad masks, non-constexpr use, or out-of-range constant values are converted into build-time failures.

## `sources/bpf-next/include/drm/intel/step.h`
Defines a symbolic Intel stepping enum using macro expansion for `A0` through `J3`, plus `STEP_NONE`, `STEP_FUTURE`, and `STEP_FOREVER`. It has no heavy dependencies and integrates as a shared vocabulary for GT/display stepping logic; the study note is that the header explicitly says symbolic values may not match hardware naming, so consumers should treat it as an abstraction rather than a raw fuse/ID encoding.

## `sources/bpf-next/include/drm/intel/xe_sriov_vfio.h`
Prototype-only interface for VFIO/SR-IOV support in Xe, covering PF lookup, migration support queries, FLR preparation/wait, suspend/resume, stop-copy/resume-data entry/exit, error state, and user-buffer migration data IO. It depends on `pci_dev`, `xe_device`, and user-pointer types, and integrates between VFIO-facing code and the PF control plane; the main risk is sequencing, because many operations are paired enter/exit transactions and all assume a nonzero VF ID.

## `sources/bpf-next/include/drm/spsc_queue.h`
Inline implementation of a lockless single-producer/single-consumer queue built from `spsc_node`, `spsc_queue`, atomic tail swapping, preemption disable, and explicit memory barriers. It depends on atomics and preemption primitives, and integrates as a very lightweight internal scheduler/work queue primitive; the key risk is that correctness only holds under the exact SPSC model, so multiple producers/consumers or changed barrier ordering will break it.

## `sources/bpf-next/include/drm/task_barrier.h`
Reusable two-phase task barrier for `N` participants using semaphores and an atomic counter, with `enter`, `exit`, and `full` helpers. It depends on semaphores/atomics and integrates as a rendezvous primitive for DRM worker threads or test-like coordination; risks are manual `n` management without locking and hard deadlock if the registered participant count does not match the actual threads hitting the barrier.

## `sources/bpf-next/include/drm/ttm/ttm_allocation.h`
Small TTM configuration header defining bit-packed allocation/pool flags: beneficial order in low 8 bits, DMA coherent, DMA32, and ENOSPC propagation. It integrates into TTM pool/device initialization and depends only on standard bit macros; the study note is that flags and order share one integer, so callers must encode/decode carefully.

## `sources/bpf-next/include/drm/ttm/ttm_backup.h`
TTM backup-storage helper API: it exposes a tagged-pointer trick that converts opaque backup handles into fake `struct page *` values, plus APIs to drop, copy, back up, finalize, query capacity, and create shmem-backed backup storage. It depends on MM/shmem types and integrates into TTM’s page backup/swap paths; the main risk is the low-bit tagging scheme, which must never be mistaken for a dereferenceable real page pointer.

## `sources/bpf-next/include/drm/ttm/ttm_bo.h`
The main TTM buffer-object interface and data model: `ttm_buffer_object`, kmap objects, operation context, LRU-walk helpers, reserve/unreserve helpers, placement/validation/move/mmap/shrink APIs, and BO-LRU cursor machinery. It depends heavily on GEM, reservation objects, `ttm_device`, `ttm_resource`, and `ttm_tt`, and integrates as the core contract every TTM driver programs against; major risks are complex locking/lifetime rules around `resv`, `lru_lock`, workqueue-delayed deletion, and move/eviction interactions.

## `sources/bpf-next/include/drm/ttm/ttm_caching.h`
Defines TTM’s three CPU caching modes (`ttm_uncached`, `ttm_write_combined`, `ttm_cached`) and the `ttm_prot_from_caching()` helper. It depends on page-table types and integrates into page allocation, IO mapping, and mmap protection setup; the main study point is that `ttm_cached` is only safe when devices snoop CPU caches, which is an external hardware contract not enforced here.

## `sources/bpf-next/include/drm/ttm/ttm_device.h`
Top-level TTM device/global state header: global BO accounting (`ttm_glob`), the driver callback table `ttm_device_funcs`, and per-device state (`ttm_device`) with managers, page pool, LRU lock, address-space mapping, and delayed-delete workqueue. It depends on TTM resource/pool headers and integrates as the entry point for bringing TTM into a driver; risks center on callback completeness/correctness and on global/per-device state coupling through manager arrays and shared shrink/swap infrastructure.

## `sources/bpf-next/include/drm/ttm/ttm_execbuf_util.h`
Helper API for reserving/fencing lists of BOs during command submission, via `ttm_validate_buffer`, `ttm_eu_reserve_buffers()`, `ttm_eu_backoff_reservation()`, and `ttm_eu_fence_buffer_objects()`. It depends on ww-mutex acquisition and fence types, and integrates into execbuf-style submit paths that need deadlock-safe multi-BO reservation; the main risk is pairing: callers must always back off or fence/unreserve, and duplicate handling changes behavior depending on whether `dups` is supplied.

## `sources/bpf-next/include/drm/ttm/ttm_kmap_iter.h`
Abstract interface for PAGE_SIZE-granular local mappings over TTM resources, via `ttm_kmap_iter` and `ttm_kmap_iter_ops` (`map_local`, `unmap_local`, `maps_tt`). It depends only on basic types and `iosys_map`, and integrates under memcpy/move paths that need generic page-by-page mapping; study note is that `maps_tt` distinguishes direct TT mappings from aperture-backed mappings even when both use TT memory.

## `sources/bpf-next/include/drm/ttm/ttm_placement.h`
Defines TTM memory-type IDs (`SYSTEM`, `TT`, `VRAM`, `PRIV`), placement flags (`CONTIGUOUS`, `TOPDOWN`, `TEMPORARY`, `DESIRED`, `FALLBACK`), and the `ttm_place` / `ttm_placement` descriptors. It integrates into allocation and eviction policy decisions with minimal dependencies; the key risk is semantic, especially that `TTM_PL_SYSTEM` is under TTM control and therefore swapable unless the driver deliberately handles that behavior.

## `sources/bpf-next/include/drm/ttm/ttm_pool.h`
Page-pool infrastructure for TTM TT pages: `ttm_pool_type`, `ttm_pool`, alloc/free, backup/restore, debugfs, and global pool-manager init/fini. It depends on MM zone/list-LRU types and TTM caching, and integrates underneath TT population and backup flows; risks are policy-heavy behavior from `alloc_flags`, NUMA/device scoping, and the complexity of mixing pooled pages with backup/restore paths.

## `sources/bpf-next/include/drm/ttm/ttm_range_manager.h`
TTM resource-manager backend built on `drm_mm`, with `ttm_range_mgr_node` extending `ttm_resource` via a flexible `mm_nodes[]` array and init/fini helpers. It depends on `ttm_resource`, `ttm_device`, and `drm_mm`, and integrates as a generic address-space allocator for VRAM/GTT-like managers; the main risk is sizing/ownership of the flexible-array node storage and the fact that bounds checks are only compile-time for constant manager types.

## `sources/bpf-next/include/drm/ttm/ttm_resource.h`
Core TTM resource-management layer: manager function table, `ttm_resource_manager`, `ttm_resource`, LRU item/bulk-move/cursor types, resource alloc/free/compatibility APIs, and IO-mapping iterator specializations. It depends on caching, fences, iosys maps, and various kernel containers, and integrates as the allocator/eviction substrate below BOs; the big risks are concurrency around `lru_lock` and eviction fences, weak BO back-references in resources, and the subtle bulk-move/cursor interaction.

## `sources/bpf-next/include/drm/ttm/ttm_tt.h`
Defines the translation-table page backing object `ttm_tt`, its flag model, swap/backup state, SG/DMA arrays, populate/unpopulate/swap/restore APIs, TT kmap iterators, and optional AGP helpers. It depends on `pagemap`, caching, and TTM iterator types, and integrates as the system-memory backing for non-fixed BOs; risks are dense flag semantics (`EXTERNAL`, `EXTERNAL_MAPPABLE`, `SWAPPED`, `BACKED_UP`, `PRIV_POPULATED`) and the fact that external-backed TTs deliberately disable assumptions that normal TTM code often relies on.

## `sources/bpf-next/include/dt-bindings/arm/coresight-cti-dt.h`
Pure DT-binding ABI header enumerating CoreSight CTI trigger signal IDs (`GEN_IO` through `ELA_DBGREQ`, capped by `CTI_TRIG_MAX`). It has no code dependencies beyond the preprocessor and integrates as the numeric contract between device tree data and CTI drivers; the risk is ABI stability, since renumbering breaks existing DTS files.

## `sources/bpf-next/include/dt-bindings/arm/mhuv3-dt.h`
Very small DT-binding header defining three MHUv3 channel/type constants (`DBE_EXT`, `FCE_EXT`, `FE_EXT`). Its role is purely numeric DTS/driver coordination, with the usual risk that these IDs are externally visible ABI and must stay stable.

## `sources/bpf-next/include/dt-bindings/arm/qcom,ids.h`
Qualcomm SoC/board ID catalog used by older DTS, bootloaders, and `socinfo`, plus the `QCOM_BOARD_ID()` packing macro. It is effectively an ABI constant table rather than executable code, integrating across firmware, DT, and drivers; the main risks are typo-prone manual maintenance and the fact that values are externally consumed, so changes must preserve established numbers.

## `sources/bpf-next/include/dt-bindings/arm/ux500_pm_domains.h`
Minimal DT-binding header for UX500 PM domains, defining `DOMAIN_VAPE` and `NR_DOMAINS`. It integrates as a shared index contract between DTS and PM-domain code; the only real study note is that `NR_DOMAINS` must evolve with any future additions.

## `sources/bpf-next/include/dt-bindings/ata/ahci.h`
DT-binding constants for AHCI HBA/platform capabilities, split into generic HBA bits (`HBA_SSS`, `HBA_SMPS`) and port-specific capability bits (`HBA_PORT_*`). It integrates as a shared numeric vocabulary between DT and AHCI platform drivers; the main risk is mixing host-wide and per-port bitspaces.

## `sources/bpf-next/include/dt-bindings/bus/moxtet.h`
Numeric constants for the Turris Mox module bus IRQ layout, including computed `MOXTET_IRQ_PERIDOT(n)`. It has no real dependencies and integrates as a stable DTS/driver numbering scheme; the risk is tight coupling to one fixed interrupt-layout design.

## `sources/bpf-next/include/dt-bindings/bus/ti-sysc.h`
Common TI SYSCONFIG bit definitions across OMAP/DRA7/PRUSS families, plus standard idle-mode enum values. It integrates into both DT-facing configuration and driver-side register programming; the main risk is family overlap, where similarly named bits are not interchangeable across all TI sysc variants.

## `sources/bpf-next/include/dt-bindings/clock/actions,s500-cmu.h`
Clock ID inventory for the Actions Semi S500 CMU, covering fixed, PLL, system, peripheral, and extra clocks with a final `CLK_NR_CLKS`. It is a DT/provider-consumer ABI table, and the main risk is flat manual numbering: any reorder or mismatch between provider and client drivers breaks clock lookup.

## `sources/bpf-next/include/dt-bindings/clock/actions,s700-cmu.h`
Equivalent clock-ID table for the Actions S700 platform, spanning PLLs, system buses, media blocks, USB, HDMI, Ethernet, and more. Integration is the same DTS clock-index ABI; study note is that the list mixes topology levels (root PLLs, muxes, leaf gates) in one namespace, increasing maintenance burden.

## `sources/bpf-next/include/dt-bindings/clock/actions,s900-cmu.h`
S900 CMU clock index header with fixed, PLL, system, peripheral, GPU, USB, EDP, DDR, and Ethernet clocks. It is a stable clock-provider ABI for DT consumers, and the main risk is again flat numeric stability rather than algorithmic behavior.

## `sources/bpf-next/include/dt-bindings/clock/agilex-clock.h`
Clock IDs for Intel Agilex/SoCFPGA, grouped into fixed-rate, PLL, fixed-factor, and gated clocks. It integrates as a DT clock-provider ABI, and the main study note is that IDs reflect hierarchy but are still just flat integers that must remain synchronized with the provider implementation.

## `sources/bpf-next/include/dt-bindings/clock/alphascale,asm9260.h`
ASM9260 clock ID definitions for AHB-gated peripherals and divider outputs. It serves as the DTS/provider-consumer ABI; visible risk: `CLKID_SYS_UART4` is assigned `56`, the same value already used by `CLKID_SYS_UART3`, so consumers would alias unless that duplication is intentional.

## `sources/bpf-next/include/dt-bindings/clock/am3.h`
AM3 clockctrl index macros derived from PRCM register offsets, organized by clock domain (`l4ls`, `l3s`, `l3`, `wkup`, etc.). It integrates as a shared indexing scheme between TI clockctrl drivers and DT data; the main risk is that these are offset-derived IDs, so using the wrong base-domain macro silently computes the wrong index.

## `sources/bpf-next/include/dt-bindings/clock/am4.h`
AM4 counterpart to `am3.h`, again using per-domain base offsets and `*_CLKCTRL_INDEX()` math to derive indices for many modules. Its role is the same TI clockctrl ABI, and the main study note is that correctness depends more on choosing the right offset family than on the individual constant names.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,a1-peripherals-clkc.h`
Large flat Amlogic A1 peripheral clock namespace containing root inputs, gates, muxes, dividers, and composite clocks. It integrates as the DT ABI for the peripheral clock controller; the main risk is the density of mixed abstraction levels in one number space, which makes renumbering impossible and provider/client mismatches easy.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,a1-pll-clkc.h`
A1 PLL clock IDs for fixed/fclk/hifi/sys PLL outputs. It is a smaller companion ABI to the peripheral controller header; the key risk is simple numeric drift between provider definitions and consumers.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,c3-peripherals-clkc.h`
Very large C3 peripheral/system/media/NNA clock ID table, mixing gates, AXI clocks, muxes/dividers, and composite outputs. It integrates as the DT/provider ABI for the C3 peripheral clock controller; the main study note is that consumers need exact provider ordering because the header exposes no structure beyond flat IDs.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,c3-pll-clkc.h`
C3 PLL/fclk/MCLK clock IDs used by the C3 PLL controller. It has the same ABI role as other clock-ID headers, and the main risk is keeping this namespace aligned with the PLL provider block.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,c3-scmi-clkc.h`
Firmware-managed C3 clock IDs exposed through SCMI rather than direct register programming. Integration role is cross-boundary ABI between kernel SCMI clients and firmware tables; the risk is stronger than normal DT headers because renumbering requires firmware and kernel to move together.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,s4-peripherals-clkc.h`
Extensive S4 peripheral/media clock index header covering RTC/CEC, video clocks, VPU/VDEC/HEVC, SD/eMMC, PWM, demod, HDCP, and many system gates. It integrates as the S4 DT/provider ABI; the main risk is manual maintenance of a huge mixed namespace, and the visible symbol `CLKID_RTC_32K_XATL` is worth noting as an unusual spelling that consumers must match exactly.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,s4-pll-clkc.h`
S4 PLL/MPLL/fclk ID inventory for the PLL clock controller. It is purely ABI data with the usual stability requirement; there is little logic here beyond consistent numbering.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-peripherals-clkc.h`
T7 peripheral and system clock namespace, including dual-divider RTC/CEC, DSPA/DSPB, media, SD/eMMC, SPI, SARADC, PWM, and large `SYS_*` gate coverage. It integrates as the DT/provider ABI for T7 peripheral clocks; the main risk is high coupling between provider implementation and consumers because many IDs correspond to intermediate mux/div stages rather than only leaf clocks.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-pll-clkc.h`
T7 PLL-provider IDs split conceptually by provider groups (`GP0`, `GP1`, `HIFI`, `PCIE`, `MPLL`, `HDMI`, `MCLK`), with numbering restarted inside each group comment section. Integration-wise this suggests per-block/local namespaces rather than one global list; the risk is assuming IDs are globally unique across different T7 PLL providers.

## `sources/bpf-next/include/dt-bindings/clock/amlogic,t7-scmi.h`
SCMI-exposed T7 top-level clock IDs for firmware-managed PLL, fclk, system, AXI, and CPU/A73 clocks. It integrates as a firmware ABI rather than a direct MMIO provider contract; the key study note is that these numbers must stay synchronized with the SCMI server/firmware tables, not just kernel code.
