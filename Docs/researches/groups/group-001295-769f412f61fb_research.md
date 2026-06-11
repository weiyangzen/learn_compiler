## `sources/bpf-next/drivers/firmware/dmi_scan.c`
- Purpose: kernel DMI/SMBIOS discovery and decode path. It scans EFI-provided SMBIOS entry points or legacy memory ranges, parses records, caches system identity strings, onboard device metadata, and DIMM metadata, and exposes raw tables in sysfs.
- Important symbols: `dmi_scan_machine()`, `dmi_present()`, `dmi_smbios3_present()`, `dmi_decode_table()`, `dmi_setup()`, `dmi_walk()`, `dmi_check_system()`, `dmi_find_device()`, `dmi_get_date()`. Exported globals include `dmi_kobj`, `dmi_available`; exported helpers include `dmi_get_system_info()`, `dmi_memdev_*()`.
- Configuration/dependencies: uses EFI config tables when `EFI_CONFIG_TABLES` is set, otherwise optional non-EFI fallback behind `CONFIG_DMI_SCAN_MACHINE_NON_EFI_FALLBACK`. Depends on arch hooks like `dmi_early_remap()` and on sysfs/kobject infrastructure.
- Integration role: foundational firmware identity service used by later match tables and by CPER memory-location decoding (`dmi_memdev_name()`/size/type helpers). Also publishes `/sys/firmware/dmi/tables/{smbios_entry_point,DMI}`.
- Risks: robust against malformed firmware, but still trusts many byte offsets from SMBIOS structures; memory device parsing uses fixed structure offsets and version-length guards, so malformed lengths are a key study point. `dmi_len` may be trimmed during decode, affecting later raw table exposure.

## `sources/bpf-next/drivers/firmware/edd.c`
- Purpose: exposes BIOS EDD disk metadata gathered earlier in x86 boot via sysfs under firmware/EDD nodes.
- Important symbols: `struct edd_device`, `struct edd_attribute`, `edd_show_*()` attribute renderers, `edd_has_edd30()`, `edd_get_pci_dev()`, `edd_device_register()`, `edd_init()/edd_exit()`.
- Dependencies: global boot-populated `edd` data (`edd_info`, MBR signatures), sysfs `kobject`/`kset`, PCI lookup helpers, block/device headers. Module registers at `late_initcall`.
- Integration role: converts firmware INT13/EDD data into per-disk sysfs attributes like `host_bus`, `interface`, geometry, `raw_data`, and optional symlink to matching PCI device.
- Risks: firmware strings and parameter blocks may be inconsistent; EDD 3.0 detection relies on magic key, fixed `device_path_info_length == 44`, and checksum over a byte range. PCI matching assumes domain 0 and only `"PCI"`/`"XPRS"` style paths.

## `sources/bpf-next/drivers/firmware/efi/Kconfig`
- Purpose: configuration surface for EFI runtime, stub, capsule, CPER, Apple properties, pstore backend, ESRT/RCI2/OVMF exposure, and related security/runtime behavior.
- Important configuration: `EFI_VARS_PSTORE`, `EFI_SOFT_RESERVE`, `EFI_DXE_MEM_ATTRIBUTES`, `EFI_ZBOOT`, `EFI_ARMSTUB_DTB_LOADER`, `EFI_CAPSULE_LOADER`, `APPLE_PROPERTIES`, `EFI_RCI2_TABLE`, `EFI_DISABLE_RUNTIME`, `OVMF_DEBUG_LOG`, `UNACCEPTED_MEMORY`, `TEE_STMM_EFI`, `EFI_SBAT_FILE`.
- Dependencies: many options hinge on `EFI`, `EFI_STUB`, `X86`, `ACPI`, `OPTEE`, or arch-specific conditions. Several options select helper subsystems like `UCS2_STRING`, `EFI_DEV_PATH_PARSER`, `CRYPTO_LIB_SHA256`.
- Integration role: gates which source files in `drivers/firmware/efi/` and `libstub/` are built, and controls default runtime/security policy.
- Study notes/risk: several options alter boot-time security/perf semantics (`EFI_DISABLE_PCI_DMA`, `RESET_ATTACK_MITIGATION`, `EFI_DISABLE_RUNTIME`); defaults matter because many are enabled implicitly.

## `sources/bpf-next/drivers/firmware/efi/Makefile`
- Purpose: build wiring for the EFI core, runtime wrappers, arch runtime pieces, sysfs table exporters, capsule support, early console, CPER decoders, and libstub subtree.
- Important build rules: core `obj-$(CONFIG_EFI)` includes `efi.o vars.o reboot.o memattr.o tpm.o memmap.o`; arch-specific `efi-init.o` plus runtime objects for ARM/ARM64/RISC-V; `subdir-$(CONFIG_EFI_STUB) += libstub`.
- Dependencies/config tie-ins: each object is keyed directly to Kconfig symbols like `CONFIG_EFI_ESRT`, `CONFIG_APPLE_PROPERTIES`, `CONFIG_OVMF_DEBUG_LOG`, `CONFIG_TEE_STMM_EFI`.
- Integration role: defines the composition of the firmware subsystem and isolates stub code in `libstub/`.
- Risk/study notes: `runtime-wrappers.o` explicitly disables KASAN instrumentation, a clue that runtime service mappings can violate normal kernel addressability assumptions.

## `sources/bpf-next/drivers/firmware/efi/apple-properties.c`
- Purpose: parses Apple-specific EFI setup data containing device property blobs and attaches them as software nodes to Linux devices.
- Important symbols: `struct properties_header`, `struct dev_header`, `unmarshal_key_value_pairs()`, `unmarshal_devices()`, `map_properties()`, boot arg `dump_apple_properties`.
- Dependencies: x86 Apple platform detection (`x86_apple_machine`), `boot_params.hdr.setup_data`, EFI device-path parser (`efi_get_device_by_path()`), property API (`device_create_managed_software_node()`), UCS2-to-UTF8 conversion.
- Integration role: bridges firmware-provided Apple device properties into generic Linux property lookup paths for device drivers.
- Risks: heavily length-driven binary parsing; malformed lengths or path parsing failures are handled, but parsing uses arithmetic on firmware blobs and study should focus on bounds logic and cleanup/freeing of names and entries.

## `sources/bpf-next/drivers/firmware/efi/arm-runtime.c`
- Purpose: ARM/arm64 runtime-service enablement. Builds a dedicated `efi_mm`, maps runtime regions, applies permissions, and turns on runtime calls after boot services exit.
- Important symbols: `efi_virtmap_init()`, `arm_enable_runtime_services()`, `efi_virtmap_load()/unload()`, `arm_dmi_init()`.
- Dependencies: EFI memory map iteration, arch mapping helpers (`efi_create_mapping`, `efi_set_pgd`), memattr permission application, `efi_native_runtime_setup()`, optional DMI on ARM via UEFI.
- Integration role: the ARM-side handoff from early EFI presence to usable runtime services, plus early DMI initialization needed by later arch initcalls.
- Risks: if any runtime descriptor has `virt_addr == U64_MAX` or mapping creation fails, runtime is disabled. Soft-reserved resource insertion is best-effort and can leak allocated `resource` structs if later code never consumes them.

## `sources/bpf-next/drivers/firmware/efi/capsule-loader.c`
- Purpose: userspace-facing `/dev/efi_capsule_loader` misc device that accepts streamed capsule binaries and submits them to firmware.
- Important symbols: `struct capsule_info` usage, `efi_capsule_write()`, `efi_capsule_setup_info()` (`__weak` override point), `efi_capsule_submit_update()`, `efi_free_all_buff_pages()`.
- Dependencies: runtime services must be enabled; uses page allocation/kmap, `efi_capsule_supported()`, and `efi_capsule_update()` from `capsule.c`.
- Integration role: upload path from userspace to firmware capsule runtime service, with platform override hook for non-standard capsule headers.
- Risks: state machine is strict and intentionally becomes permanently `-EIO` after an error until close/reopen. Partial uploads are discarded on release. Pointer math around first-page header accumulation (`kbuff - cap_info->count`) is worth close review.

## `sources/bpf-next/drivers/firmware/efi/capsule.c`
- Purpose: core EFI capsule submission logic, including capability checks, scatter-gather descriptor construction, pending-state tracking, and reboot coordination.
- Important symbols: `efi_capsule_supported()`, `efi_capsule_update()`, `efi_capsule_update_locked()`, `efi_capsule_pending()`, `capsule_mutex`, `stop_capsules`, `efi_reset_type`.
- Dependencies: EFI runtime `query_capsule_caps` and `update_capsule`, page allocator, arch cache-flush hook `efi_capsule_flush_cache_range()` on ARM/arm64, reboot notifier.
- Integration role: shared backend for capsule loader and any in-kernel callers; enforces supported flags and reset-type consistency across pending capsules.
- Risks: pending/reset state is intentionally serialized but `efi_capsule_pending()` alone is racy for general callers; only reboot-time usage is described as safe. SG descriptor construction assumes caller-provided physical page list stays valid after success.

## `sources/bpf-next/drivers/firmware/efi/cper-arm.c`
- Purpose: ARM-specific decoder/printer for CPER processor error sections.
- Important symbols: string tables for register context and error subtypes, `cper_print_arm_err_info()`, `cper_print_proc_arm()`.
- Dependencies: CPER structure definitions, printk/hex dump, generic CPER string helpers from elsewhere.
- Integration role: called by generic `cper.c` when a section GUID identifies an ARM processor error record.
- Risks: trusts nested lengths from firmware records but does validate `section_length`, context sizes, and type bounds. Vendor-specific errors are intentionally skipped for detailed decode.

## `sources/bpf-next/drivers/firmware/efi/cper-x86.c`
- Purpose: IA32/x86_64-specific decoder for CPER processor error sections.
- Important symbols: GUID-to-error-type mapping via `cper_get_err_type()`, `print_err_info()`, `print_err_info_ms()`, `cper_print_proc_ia()`.
- Dependencies: CPER/ACPI types, x86 APEI hook `arch_apei_report_x86_error()`, hex dump support.
- Integration role: plugged into generic CPER section printing for `CPER_SEC_PROC_IA`.
- Risks: decoding logic depends on many bitfield macros and structure layout conventions; unknown GUIDs fall back to GUID printing. Context walking uses record-provided counts/sizes without a top-level byte budget check in this file.

## `sources/bpf-next/drivers/firmware/efi/cper.c`
- Purpose: generic CPER support: record IDs, severity helpers, bit-string formatting, validation, and section-specific pretty-printers for processor, memory, PCIe, firmware, ARM, IA, and CXL protocol records.
- Important symbols: `cper_next_record_id()`, `cper_severity_str()`, `cper_bits_to_str()`, `cper_mem_err_location()`, `cper_dimm_err_location()`, `cper_estatus_print()`, `cper_estatus_check()`.
- Dependencies: ACPI/APEI status section iteration, DMI memory-device lookup, PCIe AER types, optional ARM/x86/CXL decoders.
- Integration role: central CPER decoding library used by GHES/BERT and other error-reporting paths.
- Risks: firmware record correctness is variable; code validates headers and section sizes, but many printers still depend on validation bits and embedded lengths. DMI-based DIMM labeling is opportunistic and may report “not present”.

## `sources/bpf-next/drivers/firmware/efi/cper_cxl.c`
- Purpose: pretty-printer for the CXL Protocol Error CPER section.
- Important symbols: `cxl_cper_print_prot_err()`, `prot_err_agent_type_strs`.
- Dependencies: CPER CXL section definitions from `<cxl/event.h>`, print/hex dump helpers.
- Integration role: invoked by generic `cper.c` for `CPER_SEC_CXL_PROT_ERR`.
- Risks: interpretation of fields branches on `agent_type`; unsupported/unknown agent types silently skip several fields. The error-log pointer arithmetic depends on `dvsec_len` supplied by firmware.

## `sources/bpf-next/drivers/firmware/efi/dev-path-parser.c`
- Purpose: EFI device-path parser that resolves ACPI/PPCI/end nodes into instantiated Linux `struct device *`.
- Important symbols: `parse_acpi_path()`, `parse_pci_path()`, `parse_end_path()`, public `efi_get_device_by_path()`.
- Dependencies: ACPI namespace iteration/matching, PCI child lookup, EFI device path node definitions.
- Integration role: lookup primitive used by Apple property unmarshalling and any other EFI-device-path-to-device bridge.
- Risks: supports only a narrow node set visible here (ACPI, PCI, END); everything else returns `-ENOTSUPP`. Caller must manage `put_device()` and consumed length carefully.

## `sources/bpf-next/drivers/firmware/efi/earlycon.c`
- Purpose: framebuffer-backed EFI early console (`earlycon=efifb`) for very early text output.
- Important symbols: `efi_earlycon_setup()`, `efi_earlycon_write()`, `efi_earlycon_remap_fb()`, `efi_earlycon_scroll_up()`, `efi_earlycon_reprobe()`.
- Dependencies: `sysfb_primary_display`, early mapping APIs, font subsystem, console registration state.
- Integration role: boot diagnostics before full console drivers, with optional persistence under `keep_bootcon`.
- Risks: assumes 32bpp framebuffer and does direct pixel writes. Scroll logic tracks prior line widths in a fixed `efi_x_array[1024]`; large numbers of text rows or unusual resolutions are worth checking against `max_line_y`.

## `sources/bpf-next/drivers/firmware/efi/efi-bgrt.c`
- Purpose: validates and reserves the ACPI BGRT boot-logo image so userspace/kernel consumers can rely on it.
- Important symbols: globals `bgrt_tab`, `bgrt_image_size`, `efi_bgrt_init()`.
- Dependencies: ACPI BGRT table, EFI memory-type lookup, early remap, `efi_mem_reserve()`.
- Integration role: records a validated BGRT image address/size and prevents the image memory from being reclaimed.
- Risks: only accepts BMP magic and certain EFI memory types. Invalid tables are zeroed back out, so downstream code must tolerate absent BGRT data.

## `sources/bpf-next/drivers/firmware/efi/efi-init.c`
- Purpose: non-x86 EFI bootstrap from FDT-supplied parameters. Initializes EFI system/config tables, ingests the EFI memory map into memblock, and initializes primary display handoff.
- Important symbols: `efi_init()`, `uefi_init()`, `reserve_regions()`, `init_primary_display()`, `efi_to_phys()`, `is_usable_memory()`.
- Dependencies: FDT parameter extraction (`efi_get_fdt_params()`), memmap init helpers, memblock, `sysfb_primary_display`, ESRT/MOK init hooks.
- Integration role: main early EFI bring-up path for architectures that get EFI metadata from device tree.
- Risks: `reserve_regions()` discards previously discovered memblocks except KHO scratch regions, so its ordering is critical. Memory usability is conditioned on cacheability attributes, not just EFI type.

## `sources/bpf-next/drivers/firmware/efi/efi-pstore.c`
- Purpose: pstore backend storing crash logs in EFI variables.
- Important symbols: module params `record_size`, `pstore_disable`; `efi_pstore_read()`, `efi_pstore_write()`, `efi_pstore_erase()`, `efivars_pstore_init()/exit()`.
- Dependencies: efivar runtime API and locking, pstore core, UCS2 conversion. Requires write-capable variables support.
- Integration role: persistent crash/dmesg storage in firmware variable space under `LINUX_EFI_CRASH_GUID`.
- Risks: record naming is format-sensitive and backward-compatible with older naming schemes. Variable enumeration depends on firmware `GetNextVariable()` quirks; code hardcodes a 512-byte probe size due to buggy firmware.

## `sources/bpf-next/drivers/firmware/efi/efi.c`
- Purpose: central EFI subsystem state and sysfs registration. Parses cmdline options, exposes `/sys/firmware/efi`, registers generic efivar ops, processes config tables, reserves special regions, and offers helper APIs.
- Important symbols: global `struct efi efi`, `efi_runtime_disabled()`, `efi_config_parse_tables()`, `efi_mem_reserve()`, `efi_mem_desc_lookup()`, `efi_status_to_err()`, `efisubsys_init()`, `efi_find_mirror()`.
- Dependencies: EFI runtime/config table interfaces, memblock, sysfs/kobject, workqueues, platform devices, reboot notifier, optional ACPI SSDT loading/debugfs/OVMF/CocoSecret support.
- Integration role: root of the EFI firmware subsystem; many other files consume global table addresses, flags, workqueue, and exported helpers from here.
- Risks: very stateful early-init code. Table usability checks, random-seed consumption/zeroing, memreserve linked-list walking, and runtime-service masking all happen here; ordering bugs would have broad impact. `efi_mem_reserve_persistent()` mutates a firmware-visible linked list with only a spinlock around the list head update.

## `sources/bpf-next/drivers/firmware/efi/efibc.c`
- Purpose: EFI Bootloader Control module that writes reboot intent and optional one-shot boot target into EFI variables on restart/shutdown.
- Important symbols: `efibc_set_variable()`, reboot notifier `efibc_reboot_notifier_call()`, module init/exit.
- Dependencies: EFI `set_variable` runtime service, reboot notifier chain, UCS2 string handling.
- Integration role: user-visible reboot-string bridge for compliant bootloaders using `LoaderEntryOneShot` and `LoaderEntryRebootReason`.
- Risks: copies reboot command bytes directly into UCS2 code units by widening ASCII bytes; non-ASCII reboot strings are not meaningfully encoded.

## `sources/bpf-next/drivers/firmware/efi/embedded-firmware.c`
- Purpose: scans EFI boot-services code regions for known embedded peripheral firmware blobs selected by DMI match tables, verifies them by SHA-256, and caches them.
- Important symbols: `efi_embedded_fw_list`, `efi_embedded_fw_checked`, `efi_check_for_embedded_firmwares()`, `efi_check_md_for_embedded_firmware()`, `efi_get_embedded_fw()`.
- Dependencies: DMI match tables (visible use of `touchscreen_dmi_table`), EFI memory descriptors, SHA-256, memremap.
- Integration role: firmware extraction helper for device drivers/tests that need opaque vendor blobs embedded in firmware memory.
- Risks: scanning assumes firmware blobs live only in `EFI_BOOT_SERVICES_CODE` and start on 8-byte boundaries. That assumption is called out in comments and is the main limitation.

## `sources/bpf-next/drivers/firmware/efi/esrt.c`
- Purpose: validates the EFI System Resource Table early, reserves its memory, then publishes top-level ESRT metadata and per-entry sysfs objects.
- Important symbols: `efi_esrt_init()`, `esrt_sysfs_init()`, `esre_create_sysfs_entry()`, top-level attrs like `fw_resource_count`, per-entry attrs like `fw_class`, `capsule_flags`.
- Dependencies: EFI config tables/memmap, memblock reservation, sysfs/kobject/kset.
- Integration role: read-only discovery surface for updatable firmware resources compatible with EFI capsules.
- Risks: only supports ESRT resource version 1 and caps `fw_resource_count` at 128 as a local sanity policy. It expects the whole table to fit in one EFI memory-map entry.

## `sources/bpf-next/drivers/firmware/efi/fdtparams.c`
- Purpose: extracts EFI system-table and memory-map parameters from device tree for native or Xen-paravirt boot flows.
- Important symbols: `efi_get_fdt_prop()`, `efi_get_fdt_params()`, `dt_params[]`.
- Dependencies: libfdt, OF boot blob `initial_boot_params`, EFI debug flagging.
- Integration role: front door for `efi-init.c` on DT-based platforms.
- Risks: property parsing only handles 4-byte and 8-byte values and saturates 64-bit inputs into 32-bit targets. Missing first property at a matching node makes EFI discovery fail for that path.

## `sources/bpf-next/drivers/firmware/efi/libstub/Makefile`
- Purpose: specialized build rules for EFI stub code that executes pre-kernel, often with MMU disabled or unusual relocation constraints.
- Important build features: strips ftrace/stack protector/SCS/CFI/LTO, marks objects freestanding, controls arch-specific PIC/PIE flags, builds `.stub.o` copies via `objcopy`, and verifies absence of forbidden absolute relocations.
- Dependencies/config tie-ins: conditional arch object sets (`arm32-stub.o`, `arm64.o`, `x86-stub.o`, `riscv-stub.o`, etc.), optional `fdt.o`, `zboot` pieces, unaccepted-memory helpers.
- Integration role: ensures stub objects are linked in a way compatible with firmware execution rather than normal kernel execution.
- Risks/study notes: relocation filtering is architecture-specific and central to stub correctness. Section rewriting/prefixing on ARM64/RISC-V/LoongArch is a major ABI detail.

## `sources/bpf-next/drivers/firmware/efi/libstub/alignedmem.c`
- Purpose: aligned EFI page allocation helper for the stub.
- Important symbols: `efi_allocate_pages_aligned()`.
- Dependencies: EFI boot services `allocate_pages`/`free_pages`, arch-defined `EFI_ALLOC_ALIGN`/`EFI_ALLOC_LIMIT`.
- Integration role: low-level allocator used by stub code that needs stricter-than-page alignment while still respecting EFI allocation semantics.
- Risks: uses “allocate extra then free slack” strategy; correctness depends on page alignment arithmetic and on `align >= EFI_ALLOC_ALIGN`.

## `sources/bpf-next/drivers/firmware/efi/libstub/arm32-stub.c`
- Purpose: ARM32 EFI stub platform checks, CPU-state preservation, and kernel image placement logic.
- Important symbols: `efi_entry_state`, `check_platform_features()`, `efi_handle_post_ebs_state()`, `handle_kernel_image()`, installed config table `LINUX_EFI_ARM_CPU_STATE_TABLE_GUID`.
- Dependencies: EFI boot services, ARM CPSR/SCTLR access, LPAE capability probing, image layout constants like `TEXT_OFFSET` and `MAX_UNCOMP_KERNEL_SIZE`.
- Integration role: ARM32-specific pre-boot setup and relocation logic before entering the decompressed kernel.
- Risks: relocation math intentionally exploits unused slack before `TEXT_OFFSET`; understanding reserved vs freed subranges is important. LPAE compatibility is enforced only when that kernel option is enabled.

## `sources/bpf-next/drivers/firmware/efi/libstub/arm64-stub.c`
- Purpose: arm64 EFI stub kernel relocation wrapper and entrypoint offset handling for the linked-in stub case.
- Important symbols: `handle_kernel_image()`, `primary_entry_offset()`, `efi_icache_sync()`.
- Dependencies: arm64 image symbols (`_text`, `_edata`, `__inittext_end`, `_end`), KASLR helper `efi_kaslr_relocate_kernel()`, cache maintenance.
- Integration role: computes code/data footprint and delegates actual relocation/KASLR decisions to shared arm64 stub logic.
- Risks: treats bogus `image->image_base` as firmware bug and corrects it locally; reserved size includes BSS/data tail, so callers must not assume image size alone is enough.

## `sources/bpf-next/drivers/firmware/efi/libstub/arm64.c`
- Purpose: arm64 stub runtime behavior: broken-firmware detection for `SetVirtualAddressMap()`, granule support checks, cache sync after relocation, and final kernel entry jump.
- Important symbols: `system_needs_vamap()`, `check_platform_features()`, `efi_cache_sync_image()`, `primary_entry_offset()` (`__weak` default), `efi_enter_kernel()`.
- Dependencies: SMBIOS record/string helpers, CPU ID register reads, cache maintenance ops, image remapping.
- Integration role: arm64 policy/quirk layer around the common stub path.
- Risks: firmware quirk detection is based on SMBIOS type 4 contents and SoC IDs visible here; false negatives would keep `efi_novamap` enabled on broken systems. Cache sync behavior varies with `CONFIG_ARM64_WORKAROUND_CLEAN_CACHE`.

## `sources/bpf-next/drivers/firmware/efi/libstub/bitmap.c`
- Purpose: local bitmap set/clear primitives for the stub build.
- Important symbols: `__bitmap_set()`, `__bitmap_clear()`.
- Dependencies: only `<linux/bitmap.h>` macros/types.
- Integration role: provides small standalone bitmap helpers because the stub cannot freely reuse all kernel runtime pieces.
- Risks/study notes: straightforward word-at-a-time logic; worth noting no SPDX header is present in the visible snippet.

## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-entry.c`
- Purpose: generic PE/COFF EFI entrypoint for non-x86 EFI stub flows.
- Important symbols: `efi_pe_entry()`, `alloc_primary_display()`, `kernel_image_offset`, `kernel_image_addr()`.
- Dependencies: EFI loaded image protocol, stub helpers `efi_handle_cmdline()`, `handle_kernel_image()`, `efi_stub_common()`, optional primary display handoff storage.
- Integration role: top-level control flow from firmware into the Linux EFI stub: validate system table, fetch command line, relocate kernel, run common stub path, free temporary allocations.
- Risks: lifetime of `image_addr`/`reserve_addr` cleanup depends on `efi_stub_common()` semantics; this file assumes those frees are correct even on failure paths after relocation.
