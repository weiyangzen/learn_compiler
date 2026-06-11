## `sources/bpf-next/drivers/interconnect/qcom/x1e80100.c`
- Purpose: Qualcomm RPMh interconnect topology description for the `x1e80100` SoC. It is almost entirely declarative: defines NoC nodes, bandwidth clock managers (`qcom_icc_bcm`), fabric descriptors (`qcom_icc_desc`), and OF match entries consumed by the generic RPMh probe/remove helpers.
- Important symbols/configuration: hundreds of `static struct qcom_icc_node` entries encode node name, channel count, bus width, and graph edges via `link_nodes`; `bcm_*` objects group nodes for shared RPMh voting; `x1e80100_*` descriptors bind node arrays plus BCM arrays for each logical fabric; `qnoc_of_match` maps DT compatibles like `qcom,x1e80100-gem-noc` to those descriptors; `qnoc_driver` uses `qcom_icc_rpmh_probe`, `qcom_icc_rpmh_remove`, and `icc_sync_state`.
- Dependencies: Linux interconnect framework, OF platform bus, Qualcomm RPMh ICC support from `bcm-voter.h`, `icc-common.h`, `icc-rpmh.h`, plus DT IDs from `dt-bindings/interconnect/qcom,x1e80100-rpmh.h`.
- Integration role: this file is the SoC-specific data source that lets common Qualcomm ICC code expose bandwidth paths to clients through DT-compatible provider instances.
- Risks: correctness is entirely in the static topology tables. A wrong `link_nodes` edge, mismatched DT binding index, bad `buswidth/channels`, or missing BCM membership silently distorts bandwidth aggregation and hardware votes. Empty BCM arrays are intentional in places, but easy to misread as omissions.
- Study notes: read it as layered fabrics rather than as individual structs. Follow `*_nodes[]` arrays first, then the referenced node graph, then BCM grouping, then `qnoc_of_match`.

## `sources/bpf-next/drivers/interconnect/samsung/Kconfig`
- Purpose: Kconfig entry point for Samsung interconnect drivers.
- Important symbols/configuration: `INTERCONNECT_SAMSUNG` is a top-level bool gated by `ARCH_EXYNOS || COMPILE_TEST`; `INTERCONNECT_EXYNOS` is the actual tristate driver option, defaults to `y` on `ARCH_EXYNOS`, and depends on `INTERCONNECT_SAMSUNG`.
- Dependencies: Kconfig dependency chain only; no code here.
- Integration role: controls whether `drivers/interconnect/samsung/exynos.c` is built and exposed in menuconfig.
- Risks: `INTERCONNECT_EXYNOS` depends indirectly on `INTERCONNECT_SAMSUNG`, so disabling the umbrella option suppresses the concrete driver even on Exynos builds.
- Study notes: the split implies room for future Samsung SoC families under the same menu.

## `sources/bpf-next/drivers/interconnect/samsung/Makefile`
- Purpose: build rules for Samsung interconnect support.
- Important symbols/configuration: `exynos-interconnect-objs := exynos.o`; `obj-$(CONFIG_INTERCONNECT_EXYNOS) += exynos-interconnect.o`.
- Dependencies: `CONFIG_INTERCONNECT_EXYNOS` from the sibling Kconfig.
- Integration role: wraps `exynos.o` into the module/object name `exynos-interconnect`.
- Risks: minimal; the composite object naming matters for module naming and link composition.
- Study notes: this is a single-source driver today, but expressed as `*-objs`, so it is ready for multi-object expansion.

## `sources/bpf-next/drivers/interconnect/samsung/exynos.c`
- Purpose: generic Exynos interconnect provider that models one ICC node per provider and translates bandwidth requests into PM QoS minimum-frequency votes on the parent bus device.
- Important symbols/configuration: `struct exynos_icc_priv` stores provider state, one `icc_node`, one `dev_pm_qos_request`, and `bus_clk_ratio`; `EXYNOS_ICC_DEFAULT_BUS_CLK_RATIO` defaults conversion to 8; `exynos_icc_get_parent()` optionally resolves a parent interconnect endpoint from DT `interconnects`; `exynos_generic_icc_set()` converts aggregated bandwidth to frequencies for both src/dst and updates PM QoS; `exynos_generic_icc_xlate()` only accepts phandles pointing at `priv->dev->parent->of_node`; probe sets `provider->inter_set = true`, creates a single node named from the parent OF node, optionally links it to a parent ICC node, then registers the provider.
- Dependencies: ICC core/provider APIs, OF phandles, platform bus, PM QoS, and DT property `samsung,data-clock-ratio`.
- Integration role: acts as a bridge between the generic interconnect framework and Exynos bus/devfreq-style frequency control.
- Risks: bandwidth-to-frequency conversion is coarse integer division by `bus_clk_ratio`; bad DT ratios can under/over-vote. The `set()` path updates source QoS before destination QoS, so a destination failure leaves asymmetric state until the next update. The xlate function hard-rejects unexpected OF nodes.
- Study notes: the core design is intentionally simple: one provider node per platform device, optional parent link, PM QoS as the only actuation path.

## `sources/bpf-next/drivers/interconnect/trace.h`
- Purpose: tracepoint definitions for the interconnect framework.
- Important symbols/configuration: `TRACE_SYSTEM interconnect`; `TRACE_EVENT(icc_set_bw, ...)` logs per-node request/aggregate values during path updates; `TRACE_EVENT(icc_set_bw_end, ...)` logs final return status for a path request. Captured fields include path name, requester device name, node name, requested `avg_bw`/`peak_bw`, and node aggregate bandwidth.
- Dependencies: `linux/interconnect.h`, `linux/tracepoint.h`, and the trace generation footer via `<trace/define_trace.h>`.
- Integration role: provides observability around bandwidth programming and aggregation behavior without changing driver logic.
- Risks: `icc_set_bw_end` assumes `p->reqs[0].dev` exists; that is fine if framework invariants hold, but the tracepoint depends on those internals being populated.
- Study notes: useful when correlating a client request with node-level aggregation; `icc_set_bw` is per-node, while `icc_set_bw_end` is per-path completion.

## `sources/bpf-next/drivers/iommu/Kconfig`
- Purpose: top-level IOMMU configuration surface for generic pagetable helpers, core APIs, policy defaults, and many vendor drivers.
- Important symbols/configuration: `IOMMU_SUPPORT` gates the whole subsystem; `IOMMU_API`, `IOMMU_DMA`, `OF_IOMMU`, `IOMMU_SVA`, `IOMMU_IOPF`, and the `IOMMU default domain type` choice define shared behavior; generic pagetable options include `IOMMU_IO_PGTABLE_*`; many vendor drivers are declared here, including `MSM_IOMMU`, `EXYNOS_IOMMU`, `AMD_IOMMU`, `APPLE_DART`, `VIRTIO_IOMMU`, etc.
- Dependencies: architecture and feature predicates drive availability; several entries `select` shared core pieces like `IOMMU_API`, `IOMMU_IOVA`, `ARM_DMA_USE_IOMMU`, `IOMMU_IO_PGTABLE_*`.
- Integration role: this file is the subsystem policy hub. It controls whether shared code in `drivers/iommu/Makefile` is compiled and which vendor backends exist.
- Risks: many options force-select shared capabilities, so enabling a vendor driver can pull in substantial subsystem behavior. The default-domain choice materially changes runtime isolation/performance semantics.
- Study notes: read this in two passes: first the generic core/domain settings, then vendor-specific enablement blocks.

## `sources/bpf-next/drivers/iommu/Makefile`
- Purpose: build manifest for generic IOMMU code and vendor backends.
- Important symbols/configuration: always-descended directories `arm/ iommufd/`; generic objects like `iommu.o`, `iommu-pages.o`, `iommu-traces.o`, `dma-iommu.o`, `io-pgtable*.o`, `of_iommu.o`; vendor objects wired to matching Kconfig symbols such as `msm_iommu.o`, `exynos-iommu.o`, `apple-dart.o`; `CONFIG_GENERIC_PT` pulls `generic_pt/fmt/`.
- Dependencies: direct mapping from Kconfig symbols to objects/subdirs.
- Integration role: ties Kconfig selections to actual compilation units and ensures the core is built before backend drivers depend on it.
- Risks: ordering is mostly conventional, but incorrect symbol expectations can make a feature appear “configured” while its object is absent.
- Study notes: useful as an index of subsystem scope and where vendor implementations live.

## `sources/bpf-next/drivers/iommu/amd/Kconfig`
- Purpose: AMD IOMMU-specific configuration knobs.
- Important symbols/configuration: `AMD_IOMMU` is a bool on `X86_64 && PCI && ACPI && HAVE_CMPXCHG_DOUBLE`, and selects a large dependency set including `IOMMU_API`, `IOMMU_IOVA`, `IOMMU_SVA`, `IOMMU_IOPF`, `GENERIC_PT`, and AMD/x86 pagetable formats; `AMD_IOMMU_IOMMUFD` enables experimental IOMMUFD features; `AMD_IOMMU_DEBUGFS` exposes internal state via DebugFS with strong warnings.
- Dependencies: tightly coupled to x86/ACPI PCI systems and advanced kernel features like PASID/PRI/ATS plumbing.
- Integration role: defines the feature envelope that the AMD sources rely on, including optional nested/IOMMUFD and debug support.
- Risks: the driver is not modular here; it is a built-in bool with a broad `select` footprint. DebugFS is explicitly non-production.
- Study notes: the `select IOMMU_PT_*` lines show the AMD driver’s dependency on the newer generic pagetable infrastructure.

## `sources/bpf-next/drivers/iommu/amd/Makefile`
- Purpose: build rules for AMD IOMMU sources.
- Important symbols/configuration: base driver always includes `iommu.o init.o quirks.o ppr.o pasid.o`; optional `iommufd.o nested.o` under `CONFIG_AMD_IOMMU_IOMMUFD`; optional `debugfs.o` under `CONFIG_AMD_IOMMU_DEBUGFS`.
- Dependencies: driven by AMD-specific Kconfig symbols.
- Integration role: shows the AMD driver is split between core runtime, init path, PPR/PASID handling, optional nested/IOMMUFD support, and debug instrumentation.
- Risks: none in isolation, but it reveals that `init.c` is only one slice of the implementation.
- Study notes: useful when mapping declarations in headers to likely implementation files.

## `sources/bpf-next/drivers/iommu/amd/amd_iommu.h`
- Purpose: internal AMD IOMMU driver interface header for cross-file prototypes, globals, feature helpers, and small inline utilities.
- Important symbols/configuration: declares interrupt thread handlers, log restart helpers, domain/SVA/IOPF/PPR entry points, page-flush helpers, IRQ-domain creation, and nested-domain allocation; exposes global knobs like `amd_iommu_guest_ir`, `amd_iommu_pgtable`, `amd_iommu_pgsize_bitmap`, `amd_iommu_hatdis`; inline helpers include `check_feature()`, `amd_iommu_v2_pgtbl_supported()`, `amd_iommu_gt_ppr_supported()`, SME-aware `iommu_virt_to_phys()/iommu_phys_to_virt()`, PCI SBDF helpers, and DTE reset composition in `amd_iommu_make_clear_dte()`.
- Dependencies: `linux/iommu.h` plus the large type universe from `amd_iommu_types.h`.
- Integration role: this is the internal contract that keeps the AMD driver split across multiple translation units.
- Risks: many helpers depend on global feature registers (`amd_iommu_efr`, `amd_iommu_efr2`) being initialized correctly. `amd_iommu_make_clear_dte()` restores cached IVHD flags, so clearing a DTE is intentionally not a zeroing operation.
- Study notes: start here to understand the driver’s public internal surface before diving into implementation files.

## `sources/bpf-next/drivers/iommu/amd/amd_iommu_types.h`
- Purpose: AMD IOMMU type and register-definition hub. It defines MMIO offsets, bitfields, hardware feature masks, core driver structs, iteration macros, and interrupt-remapping formats.
- Important symbols/configuration: extensive register/feature macros such as `MMIO_*`, `FEATURE_*`, `CONTROL_*`, `DTE_*`, `CMD_*`; key structs include `amd_iommu`, `amd_iommu_pci_seg`, `protection_domain`, `nested_domain`, `iommu_dev_data`, `dev_table_entry`, `irq_remap_table`, `amd_ir_data`; iteration helpers like `for_each_iommu` and `for_each_pci_segment`; guest interrupt modes in `enum amd_iommu_intr_mode_type`.
- Dependencies: pulls in PCI, MSI, IOMMUFD, generic pagetable headers, and many kernel primitives.
- Integration role: establishes the data model shared across all AMD source files and encodes the hardware ABI the driver programs.
- Risks: hardware bitfield definitions are security-critical. A wrong constant here would corrupt DTEs, logs, command buffers, or interrupt remapping globally. Some structs intentionally overlay multiple domain implementations through unions, so misuse can be subtle.
- Study notes: this file is the reference map for the rest of the AMD driver. When reading implementation code, resolve every magic field access back here.

## `sources/bpf-next/drivers/iommu/amd/debugfs.c`
- Purpose: optional DebugFS exposure for AMD IOMMU internals: MMIO registers, PCI capability registers, command buffer contents, device-table entries, and IRQ remap tables.
- Important symbols/configuration: global `amd_iommu_debugfs` root under the generic IOMMU debugfs tree; per-IOMMU files `mmio`, `capability`, `cmdbuf`; global selector file `devid` storing an SBDF in `sbdf`, then readers `devtbl` and `irqtbl`; dump helpers `dump_dte()`, `dump_32_irte()`, `dump_128_irte()`.
- Dependencies: `CONFIG_AMD_IOMMU_DEBUGFS`, PCI config access, core AMD tables/macros, and generic IRQ remapping state from `../irq_remapping.h`.
- Integration role: strictly diagnostic; it gives operators and developers direct visibility into programmed hardware/software tables.
- Risks: `sbdf` is a global mutable selector, so reads are not per-open/per-reader. Bounds checks exist, but this still exposes sensitive low-level state and is explicitly not for production use. Output interpretation depends on current `amd_iommu_guest_ir` mode.
- Study notes: useful for understanding runtime state layout because it prints the exact packed DTE/IRTE words the hardware sees.

## `sources/bpf-next/drivers/iommu/amd/init.c`
- Purpose: large AMD IOMMU initialization, teardown, firmware parsing, interrupt setup, suspend/resume, command-line parsing, SNP handling, and state-machine orchestration file.
- Important symbols/configuration: ACPI IVRS/IVHD/IVMD parsing structs and constants; global state such as `amd_iommu_efr`, `amd_iommu_efr2`, `amd_iommu_pgtable`, `amd_iommu_guest_ir`, `amd_iommu_snp_en`, `amd_iommu_pre_enabled`; init state machine `enum iommu_init_state` plus `state_next()`/`iommu_go_to_state()`; PCI-segment table allocation helpers; hardware programming helpers like `iommu_set_device_table()`, `iommu_enable_command_buffer()`, `iommu_enable_event_buffer()`, `iommu_enable_gt()/ga()/xt()`, `early_enable_iommu()`; firmware-derived setup via `init_iommu_from_acpi()` and memory definitions via `init_unity_map_range()`; interrupt paths `iommu_setup_msi()` and `iommu_setup_intcapxt()`; exported entry points like `amd_iommu_detect()`, `amd_iommu_prepare()`, `amd_iommu_enable()`, `amd_iommu_disable()`, `amd_iommu_pasid_supported()`.
- Dependencies: ACPI IVRS, PCI, x86 interrupt-remapping infrastructure, generic IOMMU core, crash-kernel/kdump support, SME/SNP/SEV plumbing, syscore suspend/resume, and optional IRQ remapping / KVM SNP configs.
- Integration role: this is the control plane of the AMD driver. It discovers hardware, allocates per-segment/per-IOMMU structures, programs hardware MMIO state, wires sysfs/debugfs/irq domains, and manages special boot modes like kdump and SNP.
- Risks: very high complexity and many boot-mode branches. Notable sharp edges include kdump reuse of prior device/event/command buffers, reuse of pre-enabled translation structures, feature negotiation across heterogeneous IOMMUs by intersecting EFR/EFR2, firmware-override command-line maps, and fallback behavior when partial initialization fails but IRQ remapping is already active. This code is security-sensitive because it determines whether untranslated DMA, interrupt remapping, and page-table modes are safely enforced.
- Study notes: read in this order: global state and ACPI structs, IVRS parsing passes, buffer/MMIO setup, `early_enable_iommus()`, PCI/interrupt init, then the state machine. The comments describing the multi-pass IVRS parse and state machine are reliable guide rails.
