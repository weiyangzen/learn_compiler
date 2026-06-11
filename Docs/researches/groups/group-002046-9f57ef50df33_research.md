## `sources/bpf-next/drivers/iommu/amd/iommu.c`
Purpose: core AMD IOMMU driver implementation for device-table programming, domain lifecycle, TLB/DTE/IRT invalidation, event/PPR/GA interrupt handling, PASID-capable attach flows, and optional IRQ remapping.

Important symbols/configuration:
- Global ops/export points: `amd_iommu_ops`, `amd_iommu_register_ga_log_notifier()`, `amd_iommu_flush_all_caches()`, `amd_iommu_complete_ppr()`.
- DTE programming path: `update_dte256()`, `amd_iommu_update_dte()`, `set_dte_entry()`, `clear_dte_entry()`, `amd_iommu_set_dte_v1()`, `set_dte_gcr3_table()`, `set_dte_passthrough()`.
- Domain/page-table modes: helpers `pdom_is_v2_pgtbl_mode()`, `pdom_is_in_pt_mode()`, `pdom_is_sva_capable()`, allocators `amd_iommu_domain_alloc_paging_v1()`, `amd_iommu_domain_alloc_paging_v2()`, `amd_iommu_domain_alloc_paging_flags()`.
- Flush/command queue: `build_inv_*()`, `iommu_queue_command_sync()`, `iommu_completion_wait()`, `amd_iommu_domain_flush_pages()`, `domain_flush_pages_v1/v2()`.
- Per-device PASID/GCR3 plumbing: `setup_gcr3_table()`, `update_gcr3()`, `amd_iommu_set_gcr3()`, `amd_iommu_clear_gcr3()`.
- IRQ remap under `CONFIG_IRQ_REMAP`: IRTE alloc/update/free, MSI domain hookup, guest-mode/VAPIC helpers, `amd_iommu_create_irq_domain()`.

Dependencies:
- Linux IOMMU core, PCI ATS/PRI/PASID APIs, IRQ domain/MSI infrastructure, ACPI HID matching, generic page-table helpers (`linux/generic_pt/iommu.h`), AMD-specific headers (`amd_iommu.h`, `iommufd.h`), and optional IRQ remapping/PPR/IOPF code compiled elsewhere.
- Uses xarrays, IDA, per-device locks, and MMIO register access to hardware ring buffers and command queues.

Integration role:
- This is the hub for AMD device attach/detach and default/identity/blocked domain behavior.
- It wires iommu core callbacks to AMD hardware semantics, while delegating iommufd hooks to `iommufd.c`, nested flows to `nested.c`, PASID/SVA behavior to `pasid.c`, and page-request handling to `ppr.c`.

Risks:
- DTE updates are correctness-critical: `update_dte256()` relies on exact valid-bit ordering across split 128-bit writes; wrong sequencing can expose transient invalid hardware state.
- Many paths mix device mutexes, domain spinlocks, DTE locks, and command queue locks; lock ordering is subtle.
- Flush completion is mandatory after many invalidations; missed `iommu_completion_wait()` can leave stale translations or interrupt remap cache.
- Alias handling (`clone_aliases()`, `setup_aliases()`) means one logical attach touches multiple device IDs; bugs can produce inconsistent isolation.
- Feature-gated behavior is complex: SNP, dirty tracking, PASID, guest IR, non-present cache, force isolation, and page-table mode all alter attach/flush semantics.

Study notes:
- Read in order: DTE write helpers -> command queue/flush helpers -> attach/detach/device init -> domain allocators -> IRQ remap section.
- Pay attention to how v1, v2, passthrough, and nested/GCR3 paths share the same DTE programming surface.

## `sources/bpf-next/drivers/iommu/amd/iommufd.c`
Purpose: AMD-specific iommufd bridge exposing hardware info and virtual-IOMMU container initialization.

Important symbols/configuration:
- `amd_iommufd_hw_info()` allocates and returns `struct iommu_hw_info_amd` when type is default or AMD-specific.
- `amd_iommufd_get_viommu_size()` returns `VIOMMU_STRUCT_SIZE(struct amd_iommu_viommu, core)`.
- `amd_iommufd_viommu_init()` initializes `gdomid_array`, records the parent protection domain, installs `amd_viommu_ops`, and links the vIOMMU into `pdom->viommu_list`.
- `amd_iommufd_viommu_destroy()` removes the list entry and destroys the xarray.

Dependencies:
- iommufd kernel API, AMD domain types from `amd_iommu.h`/`amd_iommu_types.h`, xarray/list primitives.

Integration role:
- Supplies `amd_iommu_ops.hw_info`, `.get_viommu_size`, and `.viommu_init`.
- Establishes the per-vIOMMU `gdomid_array` later used by `nested.c` to map guest domain IDs to host domain IDs.

Risks:
- `user_data` is accepted but unused in init; future ABI growth must preserve this safely.
- Parent domain linkage is lock-protected only for list insertion/removal; consumers must obey `pdom->lock`.

Study notes:
- Small but important glue layer. Its main meaning is enabling nested/iommufd features, not standalone hardware control.

## `sources/bpf-next/drivers/iommu/amd/iommufd.h`
Purpose: compile-time interface wrapper for AMD iommufd support.

Important symbols/configuration:
- Under `CONFIG_AMD_IOMMU_IOMMUFD`, declares `amd_iommufd_hw_info()`, `amd_iommufd_get_viommu_size()`, `amd_iommufd_viommu_init()`.
- Otherwise defines all three to `NULL`.

Dependencies:
- Consumers are expected to place these function pointers directly into ops tables.

Integration role:
- Lets `iommu.c` assign iommufd hooks unconditionally in `amd_iommu_ops` while compiling out the feature cleanly.

Risks:
- `NULL` macro substitution is only safe because these are used as optional callbacks, not called directly without checks.

Study notes:
- This header encodes feature presence as callback availability, not stubs returning `-EOPNOTSUPP`.

## `sources/bpf-next/drivers/iommu/amd/nested.c`
Purpose: AMD nested-domain implementation for iommufd/vIOMMU, validating guest-provided DTE fragments and mapping guest domain IDs onto host domain IDs.

Important symbols/configuration:
- `validate_gdte_nested()` enforces allowed guest DTE fields: no host mode/TRP, valid guest paging mode, nonzero GCR3 when `V|GV`, reserved `GLX!=3`, host support for 5-level GPT.
- `amd_iommu_alloc_domain_nested()` copies `IOMMU_HWPT_DATA_AMD_GUEST` from userspace, validates it, and creates/looks up `guest_domain_mapping_info` in `aviommu->gdomid_array`.
- `set_dte_nested()` combines parent S2/v1 host table info with guest DTE guest-translation fields.
- `nested_attach_device()` updates the device’s DTE directly; it rejects devices with PASID already enabled.
- `nested_domain_free()` decrements mapping refcount, removes xarray entry when last user exits, and frees the allocated host domain ID.

Dependencies:
- iommufd vIOMMU plumbing from `iommufd.c`, AMD DTE helpers from `iommu.c`, xarray/refcount APIs, userspace copy helpers.

Integration role:
- Extends the parent protection domain model so a single vIOMMU can create guest-visible nested domains with stable guest-to-host domain ID translation.
- The parent domain’s S2 mapping remains authoritative; guest DTE fields only supply stage-1/nested metadata.

Risks:
- gDomID to hDomID lifetime is shared across nested domains; refcount/xarray correctness is central.
- `nested_attach_device()` only rewrites the DTE and does not do the broader attach flow from `iommu.c`; callers must ensure surrounding state is already compatible.
- Validation is conservative but must stay synchronized with DTE layout definitions.

Study notes:
- The key concept is avoiding TLB tag aliasing by translating guest DomIDs into unique host DomIDs within each vIOMMU.

## `sources/bpf-next/drivers/iommu/amd/pasid.c`
Purpose: AMD SVA/PASID management for binding device PASIDs to process page tables via per-device GCR3 entries and MMU notifiers.

Important symbols/configuration:
- Capability checks: `is_pasid_enabled()` requires PCI PASID enabled, nonzero `max_pasids`, and allocated `gcr3_tbl`; `is_pasid_valid()` requires `0 < pasid < max_pasids`.
- `iommu_sva_set_dev_pasid()` installs `domain->mm->pgd` into the device’s GCR3 table via `amd_iommu_set_gcr3()` and tracks `(dev,pasid)` in `pdom->dev_data_list`.
- `amd_iommu_remove_dev_pasid()` removes a PASID binding.
- MMU notifier ops: `sva_arch_invalidate_secondary_tlbs()` flushes PASID translations on invalidation; `sva_mn_release()` tears down all PASID bindings when the mm exits.
- `amd_iommu_domain_alloc_sva()` creates an `IOMMU_DOMAIN_SVA` domain and registers the notifier.

Dependencies:
- `amd_iommu_set_gcr3()/clear_gcr3()`, MMU notifier API, `struct mm_struct`, domain locking from `amd_iommu`.

Integration role:
- Provides the `amd_iommu_ops.domain_alloc_sva` path and the `blocked_domain_set_dev_pasid()` removal fallback in `iommu.c`.
- Works on top of per-device GCR3 support prepared during normal attach of SVA-capable domains.

Risks:
- Uses `domain->mm->pgd` directly; assumptions about mm lifetime rely on notifier registration.
- PASID 0 is explicitly excluded here because AMD uses it for non-PASID traffic.
- `pdom->dev_data_list` is a separate PASID binding list from `dev_list`; confusing the two would break teardown/flush logic.

Study notes:
- This file is mostly control-plane list/notifier code; actual hardware invalidation is delegated to `amd_iommu_dev_flush_pasid_pages()`.

## `sources/bpf-next/drivers/iommu/amd/ppr.c`
Purpose: AMD page-request log (PPR) allocation, enablement, polling, fault translation to IOPF events, and per-IOMMU IOPF queue management.

Important symbols/configuration:
- Log lifecycle: `amd_iommu_alloc_ppr_log()`, `amd_iommu_enable_ppr_log()`, `amd_iommu_free_ppr_log()`, `amd_iommu_restart_ppr_log()`.
- Entry validation/translation: `ppr_is_valid()`, `ppr_flag_to_fault_perm()`, `iommu_call_iopf_notifier()`.
- Polling path: `amd_iommu_poll_ppr_log()` handles log ring traversal, delayed entry visibility workaround, erratum clearing, and notifier dispatch.
- IOPF queue hooks: `amd_iommu_iopf_init()`, `amd_iommu_iopf_uninit()`, `amd_iommu_iopf_add_device()`, `amd_iommu_iopf_remove_device()`, `amd_iommu_page_response()`.

Dependencies:
- AMD hardware register definitions, Linux IOPF queue API, MMU notifier/fault structures, PCI device lookup, `amd_iommu_complete_ppr()` from `iommu.c`.

Integration role:
- Supplies PPR interrupt-side handling used by `iommu.c` thread handlers.
- Bridges PRI/PPR-capable devices into the generic I/O page fault reporting/response path.

Risks:
- The code assumes `dev_iommu_priv_get()` returns valid `max_pasids`; invalid device state yields dropped/failed requests.
- PPR entries are ignored or aborted for GN=0, reserved flags, unknown request types, or invalid PASIDs.
- Hardware timing/errata workarounds are explicit; removing them would be dangerous.

Study notes:
- Follow the sequence: PPR log entry -> validate -> `iopf_fault` -> `iommu_report_device_fault()` -> response returns via `amd_iommu_page_response()`.

## `sources/bpf-next/drivers/iommu/amd/quirks.c`
Purpose: DMI-based IVRS quirk injection for systems with broken IOAPIC device IDs.

Important symbols/configuration:
- `ivrs_ioapic_quirks` table maps specific system models to `(ioapic id, devid)` overrides.
- `ivrs_ioapic_quirk_cb()` calls `add_special_device(IVHD_SPECIAL_IOAPIC, ...)`.
- `amd_iommu_apply_ivrs_quirks()` runs `dmi_check_system(ivrs_quirks)` under `CONFIG_DMI`.

Dependencies:
- DMI core and AMD IVRS helper `add_special_device()`.

Integration role:
- Early platform fixup path for AMD IOMMU discovery tables; affects later device-ID resolution for IOAPIC interrupt remapping.

Risks:
- Highly platform-specific and table-driven; wrong IDs here would misroute interrupt-remap metadata.
- Entire file disappears without `CONFIG_DMI`.

Study notes:
- This is data-heavy, not algorithm-heavy; important if debugging platform-specific interrupt issues.

## `sources/bpf-next/drivers/iommu/apple-dart.c`
Purpose: complete Apple DART IOMMU driver for stream-ID-based translation/bypass/blocked domains, io-pgtable-backed mappings, DT stream discovery, groups, IRQ fault handling, and PM save/restore.

Important symbols/configuration:
- Hardware abstraction: `struct apple_dart_hw` with per-SoC register layout and callbacks; instances `apple_dart_hw_t8103`, `_usb4`, `_t6000`, `_t8110`.
- Per-device state: `struct apple_dart`, including caps (`pgsize`, `ias`, `oas`, `supports_bypass`, `four_level`) and `sid2group[]`.
- Domain state: `struct apple_dart_domain` with `pgtbl_ops`, `stream_maps`, and lazy `finalized` init.
- Stream ownership: `apple_dart_of_xlate()` builds `apple_dart_master_cfg`; `apple_dart_device_group()` merges per-device stream maps into iommu groups.
- Hardware programming helpers: `apple_dart_hw_enable_translation()`, `apple_dart_hw_enable_bypass()`, `apple_dart_hw_disable_dma()`, `apple_dart_hw_set_ttbr()`, invalidate helpers for T8020/T8110.
- Attach paths: paging `apple_dart_attach_dev_paging()`, identity `apple_dart_attach_dev_identity()`, blocked `apple_dart_attach_dev_blocked()`.
- Fault/PM paths: `apple_dart_t8020_irq()`, `apple_dart_t8110_irq()`, suspend/resume save and restore TCR/TTBR state.

Dependencies:
- Linux io-pgtable API, device tree IOMMU translation (`of_xlate`), platform/clk/IRQ APIs, generic iommu group/device registration, optional PCI support for grouping and MSI reserved regions.

Integration role:
- Registers a standalone platform IOMMU driver with identity/blocked/default paging domains.
- Uses stream IDs as the unit of isolation; one device may span up to three DARTs via `MAX_DARTS_PER_DEVICE`.

Risks:
- Domain finalization assumes compatible DART capabilities across all attached streams; mismatched pgsize/IAS are rejected in `of_xlate()`.
- Group merging contains an explicit assumption for Apple PCI topology: same bus not spread across multiple DARTs.
- TLB invalidation is always coarse per-stream map, not range-based.
- Static arrays cap streams-per-device/DART associations; unsupported topologies return errors.

Study notes:
- Read the data structures first. The main mental model is “device -> master_cfg stream maps -> domain stream maps -> TCR/TTBR programming per SID”.

## `sources/bpf-next/drivers/iommu/arm/Kconfig`
Purpose: Kconfig surface for ARM IOMMU drivers, especially ARM SMMU v1/v2 and v3 feature toggles.

Important symbols/configuration:
- `ARM_SMMU` and `ARM_SMMU_V3` are the main driver options.
- v3 feature switches include `ARM_SMMU_V3_SVA`, `ARM_SMMU_V3_IOMMUFD`, `ARM_SMMU_V3_KUNIT_TEST`, `TEGRA241_CMDQV`.
- `ARM_SMMU_V3_IOMMUFD` is gated by `IOMMUFD`.
- `ARM_SMMU_V3_SVA` selects `IOMMU_SVA`, `IOMMU_IOPF`, `MMU_NOTIFIER`.
- Legacy v1/v2 options include bypass defaults and Qualcomm-specific hooks/debug.

Dependencies:
- Architecture guards (`ARM64`, `ARM`, `ARCH_QCOM`, `KUNIT`, `IOMMUFD`) and selected helper subsystems.

Integration role:
- Controls whether the arm-smmu-v3 iommufd, SVA, and KUnit source files are compiled and linked in the ARM IOMMU subtree.

Risks:
- Experimental/help text matters: `ARM_SMMU_V3_IOMMUFD` is explicitly marked experimental.
- Some configs are built-in only or imply subsystem behavior changes such as disabling bypass by default.

Study notes:
- Useful for understanding why `arm-smmu-v3-iommufd.c`, `arm-smmu-v3-sva.c`, and `arm-smmu-v3-test.c` may or may not exist in a build.

## `sources/bpf-next/drivers/iommu/arm/Makefile`
Purpose: top-level build aggregation for ARM IOMMU drivers.

Important symbols/configuration:
- Always descends into `arm-smmu/` and `arm-smmu-v3/` subdirectories via `obj-y += ...`.

Dependencies:
- Kconfig in child directories determines actual objects selected.

Integration role:
- Build-system entry point for the ARM IOMMU subtree.

Risks:
- Minimal; behavior is entirely delegated to subdirectory makefiles.

Study notes:
- This file only establishes subtree structure.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/Makefile`
Purpose: object composition for ARM SMMUv3 core, iommufd, SVA, Tegra CMDQ-V, and KUnit test units.

Important symbols/configuration:
- `arm_smmu_v3-y := arm-smmu-v3.o`.
- Conditionally adds `arm-smmu-v3-iommufd.o`, `arm-smmu-v3-sva.o`, `tegra241-cmdqv.o`.
- `arm-smmu-v3-test.o` is a separate object under `CONFIG_ARM_SMMU_V3_KUNIT_TEST`.

Dependencies:
- Kconfig symbols from `drivers/iommu/arm/Kconfig`.

Integration role:
- Explains which optional source files extend the base `arm_smmu_v3.o` composite object versus becoming separate test modules.

Risks:
- Optional feature code is link-time compositional, so missing config support silently removes interfaces.

Study notes:
- Important when mapping symbols to config flags during code reading.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-iommufd.c`
Purpose: ARM SMMUv3 iommufd/vIOMMU support, including hardware info export, nested domain creation from userspace STEs, VM-scoped invalidation forwarding, and virtual event reporting.

Important symbols/configuration:
- `arm_smmu_hw_info()` returns `struct iommu_hw_info_arm_smmuv3` from live ID registers, with vendor impl fallback.
- Nested attach helpers: `arm_smmu_make_nested_cd_table_ste()`, `arm_smmu_make_nested_domain_ste()`, `arm_smmu_attach_dev_nested()`.
- Userspace validation/allocation: `arm_smmu_validate_vste()`, `arm_vsmmu_alloc_domain_nested()`.
- vSID/vdev integration: `arm_smmu_attach_prepare_vmaster()`, `arm_smmu_attach_commit_vmaster()`, `arm_smmu_master_clear_vmaster()`, `arm_vsmmu_vsid_to_sid()`.
- VM invalidation path: `arm_vsmmu_cache_invalidate()` with `arm_vsmmu_convert_user_cmd()` rewriting VMID/SID into physical command queue format.
- vIOMMU init/size: `arm_smmu_get_viommu_size()`, `arm_vsmmu_init()`.
- Event path: `arm_vmaster_report_event()` rewrites physical SID back to vSID before reporting to iommufd.

Dependencies:
- Core arm-smmu-v3 structures and helpers, uAPI `iommufd.h`, command queue encoding macros, iommufd vIOMMU services.

Integration role:
- Exposes ARM-specific iommufd features analogous to AMD’s `iommufd.c`/`nested.c`, but with richer invalidation ABI and VM event forwarding.
- Hooks into a parent S2 domain and lets userspace supply virtual STE policy for nested/bypass/abort behavior.

Risks:
- User invalidation commands are translated in place; opcode filtering is strict and unsupported commands return `-EIO`.
- `arm_smmu_get_viommu_size()` rejects unsupported cache-coherency or FORCE_SYNC cases, so feature availability depends on low-level hardware quirks.
- Nested attach disallows SSID use and enforces same-SMMU parentage.

Study notes:
- Key mental model: userspace controls a virtual STE, but the driver merges it with host-enforced S2 and physical SID/VMID constraints before programming hardware.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-sva.c`
Purpose: ARM SMMUv3 Shared Virtual Addressing implementation using context descriptors, ASID allocation, MMU notifiers, and PASID binding.

Important symbols/configuration:
- `arm_smmu_make_sva_cd()` builds a context descriptor from CPU MMU properties, `mm->pgd`, and device stall capability; with `mm == NULL` it builds a faulting “released” CD.
- MMU notifier ops: `arm_smmu_mm_arch_invalidate_secondary_tlbs()`, `arm_smmu_mm_release()`, `arm_smmu_mmu_notifier_free()`.
- Capability gate: `arm_smmu_sva_supported()` checks SMMU feature bits, page size, OAS, and ASID width against CPU state.
- PASID binding: `arm_smmu_sva_set_dev_pasid()` calls `arm_smmu_set_pasid()` after taking an mm reference.
- Domain lifecycle: `arm_smmu_sva_domain_alloc()`, `arm_smmu_sva_domain_free()`, notifier synchronization helper `arm_smmu_sva_notifier_synchronize()`.

Dependencies:
- MMU notifier API, ARM64 CPU feature registers, arm-smmu-v3 core ASID/domain infrastructure, io-pgtable ARM definitions.

Integration role:
- Provides the SVA-specific domain type and device PASID binding logic for ARM SMMUv3 when `ARM_SMMU_V3_SVA` is enabled.
- Couples CPU ASID/mm semantics to SMMU CDs.

Risks:
- ASID reuse is intentionally allowed before notifier callbacks finish; comment says late invalidations are harmless but this is subtle.
- SVA support depends on tight CPU/SMMU feature matching, including page size and address size.
- Release path keeps CDs valid but translation-disabled to avoid noisy bad-CD faults during dying DMA.

Study notes:
- Distinguish ordinary S1 CDs from SVA CDs: SVA derives directly from a live process `mm` and CPU architectural settings instead of a standalone io-pgtable domain.

## `sources/bpf-next/drivers/iommu/arm/arm-smmu-v3/arm-smmu-v3-test.c`
Purpose: KUnit tests for arm-smmu-v3 entry-writing correctness, especially hitless STE/CD transitions and invalidation-set bookkeeping.

Important symbols/configuration:
- Test harness types: `struct arm_smmu_test_writer`, `test_ste_ops`, `test_cd_ops`.
- Transition validators: `arm_smmu_v3_test_ste_expect_transition()`, `arm_smmu_v3_test_cd_expect_transition()`.
- Synthetic entry builders: `arm_smmu_test_make_cdtable_ste()`, `arm_smmu_test_make_s2_ste()`, `arm_smmu_test_make_s1_cd()`, `arm_smmu_test_make_sva_cd()`.
- Coverage includes bypass/abort/CD-table/S2/nested transitions, stall-enabled variants, SVA release CDs, and invalidation merge/unref/purge logic (`arm_smmu_v3_invs_test()`).
- Suite registration: `kunit_test_suites(&arm_smmu_v3_test_module)`.

Dependencies:
- KUnit, arm-smmu-v3 exported helper functions, fake minimal `arm_smmu_device`/`mm_struct` scaffolding.

Integration role:
- Encodes nontrivial behavioral expectations for hitless entry updates and invalidation reference accounting; this is a strong guide to intended semantics in the production arm-smmu-v3 code.

Risks:
- Tests are tightly coupled to entry layout and update sequencing; production changes to STE/CD safe-update rules will need synchronized test updates.
- Uses synthetic feature/device state, so it validates logic invariants, not full hardware interaction.

Study notes:
- High-value reading for understanding what “hitless” means in this codebase: entries must stay equivalent to either old or new configuration in all currently used bits throughout the transition.
