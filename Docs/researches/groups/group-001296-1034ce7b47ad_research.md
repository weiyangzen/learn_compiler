## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-helper.c`
- Purpose: shared early-boot EFI stub helpers for option parsing, load-option quirks, TPM/CC measurements, command-line conversion, initrd loading, boot-services exit, config-table lookup, key wait, and post-load image remapping.
- Important symbols/config: global knobs `efi_nochunk`, `efi_nokaslr`, `efi_novamap`, `efi_mem_encrypt`, private flags `efi_noinitrd`, `efi_nosoftreserve`, `efi_disable_pci_dma`; `efi_parse_options()` handles `nokaslr`, `quiet`, `noinitrd`, `no5lvl`, `mem_encrypt=`, `efi=...`, `video=efifb:...`.
- Dependencies: EFI boot/runtime services via `efi_bs_call()`/`efi_call_proto()`, command-line helpers like `next_arg()`/`parse_option_str()`, TPM2/CC measurement protocols, initrd file/device-path loaders, `efi_get_memory_map()`, graphics option parser.
- Integration role: central glue used by multiple arch stubs before handoff; feeds later stages with parsed policy, sanitized load options, config-table installed initrd, measured events, and a compliant `ExitBootServices()` sequence.
- Risks/study notes: `efi=` parsing overwrites some booleans rather than accumulating; `efi_load_option_unpack()` is strict and rejects malformed vendor firmware descriptors; `efi_exit_boot_services()` retries only once per spec; `efi_convert_cmdline()` truncates at last safe whitespace boundary; `efi_remap_image()` depends on firmware memory-attribute protocol correctness.

## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub.c`
- Purpose: shared non-x86 stub flow for arm/arm64/riscv-style EFI entry, display setup, runtime-map planning, initrd/random/eventlog prep, and kernel boot dispatch.
- Important symbols/config: `EFI_RT_VIRTUAL_BASE`, optional `EFI_RT_VIRTUAL_OFFSET`, `virtmap_base`, `flat_va_mapping`; `efi_handle_cmdline()`, `efi_stub_common()`, `efi_alloc_virtmap()`, `efi_get_virtmap()`.
- Dependencies: `efi_convert_cmdline()`, `efi_parse_options()`, graphics setup, initrd loading, RNG seed collection, runtime-properties config table, `efi_boot_kernel()`.
- Integration role: prepares common pre-boot environment and computes virtual mappings for `SetVirtualAddressMap()` consumers; arch-specific files supply `efi_boot_kernel()` and platform checks.
- Risks/study notes: runtime-map generation mutates `virt_addr` in-place in the memory map; `efi_novamap` short-circuits copying runtime descriptors; mapping alignment logic is tuned for mixed 4K/64K page-size kexec compatibility.

## `sources/bpf-next/drivers/firmware/efi/libstub/efistub.h`
- Purpose: core header for libstub, defining protocol wrappers, mixed-mode-safe access macros, EFI protocol/layout types, logging helpers, and cross-file function contracts.
- Important symbols/config: `efi_table_attr`, `efi_fn_call`, `efi_call_proto`, `efi_bs_call`, `efi_rt_call`; log macros; allocation constants; `EFI_MMAP_NR_SLACK_SLOTS`; protocol unions for boot/runtime/file/GOP/PCI/TPM/CC; many extern stub entry points.
- Dependencies: Linux EFI/core headers and arch `asm/efi.h`; assumes mixed-mode support may override accessor macros.
- Integration role: ABI surface tying all libstub implementation files together; also exposes structures shared with arch-specific stub code and runtime kernel code.
- Risks/study notes: many unions intentionally mirror firmware ABI exactly, so packing/layout correctness matters; `__init` is explicitly undefined to avoid section-name breakage inside stub builds.

## `sources/bpf-next/drivers/firmware/efi/libstub/fdt.c`
- Purpose: build or update a device tree for EFI-booted kernels, embed command line and EFI memory-map metadata, then exit boot services and optionally install the runtime virtual map.
- Important symbols/config: `update_fdt()`, `update_fdt_memmap()`, `allocate_new_fdt_and_exit_boot()`, `efi_boot_kernel()`, `get_fdt()`, `MAX_FDT_SIZE`.
- Dependencies: `libfdt`, `efi_alloc_virtmap()`, `efi_get_virtmap()`, `efi_exit_boot_services()`, secure-boot policy, optional `dtb=` loader, RNG for `kaslr-seed`.
- Integration role: main arm/riscv path from EFI world into FDT-based kernel entry; writes placeholder `/chosen/linux,uefi-*` properties before final in-place fixup with the last boot memory map.
- Risks/study notes: command-line `dtb=` is intentionally ignored under Secure Boot; FDT reserve map is wiped because EFI memory map becomes authoritative; failure after `ExitBootServices()` but before `SetVirtualAddressMap()` is signaled by writing `U64_MAX` into runtime `virt_addr` fields.

## `sources/bpf-next/drivers/firmware/efi/libstub/file.c`
- Purpose: locate and load files referenced from EFI load options or built-in command line, mainly for `initrd=` and `dtb=`.
- Important symbols/config: `EFI_READ_CHUNK_SIZE`, `find_file_option()`, `efi_open_device_path()`, `efi_open_volume()`, `efi_open_file()`, `handle_cmdline_files()`.
- Dependencies: EFI Simple File System/File protocols, optional DevicePathFromText protocol, built-in `CONFIG_CMDLINE`, allocation helpers, `efi_nochunk`.
- Integration role: shared file loader used by initrd and DTB code; supports concatenating multiple file arguments into one allocation.
- Risks/study notes: chunked reads work around buggy firmware but can also trigger other firmware bugs; parsing is simple LILO-style and stops file names on spaces/newlines; concatenation may reallocate and copy repeatedly; device-path loading falls back to kernel image volume.

## `sources/bpf-next/drivers/firmware/efi/libstub/find.c`
- Purpose: minimal bitmap search helpers for libstub builds.
- Important symbols/config: `FIND_NEXT_BIT` macro, `_find_next_bit()`, `_find_next_zero_bit()`.
- Dependencies: bitmap helpers/macros such as `BITMAP_FIRST_WORD_MASK`, `__ffs`, `BITS_PER_LONG`.
- Integration role: provides small utility functionality for stub code needing bitmap iteration without pulling full generic implementations.
- Risks/study notes: only the two basic variants are present; logic assumes machine-word bitmap layout and careful bounds handling via `size`/`start`.

## `sources/bpf-next/drivers/firmware/efi/libstub/gop.c`
- Purpose: parse `video=efifb:` options, pick/set a GOP mode, and export framebuffer + EDID info into kernel screen structures.
- Important symbols/config: parser state `cmdline`, option parsers for `mode=`, `WxH[-fmt/depth]`, `auto`, `list`; mode selectors `choose_mode_*`; `efi_setup_graphics()`.
- Dependencies: GOP, EDID active/discovered protocols, console input wait helper, screen/EDID structs, EFI text output.
- Integration role: common graphics initialization path for stubs that want early framebuffer setup or mode changes before handoff.
- Risks/study notes: mode listing is interactive and waits for a key/timer; primary GOP selection prefers handles exposing `EFI_CONSOLE_OUT_DEVICE_GUID`; invalid pixel formats are rejected early to avoid unusable framebuffers.

## `sources/bpf-next/drivers/firmware/efi/libstub/intrinsics.c`
- Purpose: stub-local implementations/overrides for `memcpy`, `memmove`, `memset`, and `memcmp`.
- Important symbols/config: firmware-backed `memcpy`/`memset` call boot services `copy_mem`/`set_mem` while boot services are live; fall back to local routines after EBS.
- Dependencies: `efi_system_table`, boot-services presence, optional KASAN alias handling.
- Integration role: ensures the stub can keep using basic memory ops before and after boot-services exit without pulling libc-like runtime support.
- Risks/study notes: `memmove` is aliased to `memcpy`, which is safe only because the implementation intentionally behaves like memmove; behavior switches on `boottime == NULL`.

## `sources/bpf-next/drivers/firmware/efi/libstub/kaslr.c`
- Purpose: obtain physical KASLR seed and relocate the kernel image to a randomized or fallback safe address.
- Important symbols/config: `efi_kaslr_get_phys_seed()`, `check_image_region()`, `efi_kaslr_relocate_kernel()`.
- Dependencies: RNG protocol, loaded-image-fixed protocol, memory-map fetch, random allocator, page allocator, `efi_remap_image()`, `efi_icache_sync()`.
- Integration role: shared relocation engine for arch stubs that support physical-image movement under EFI.
- Risks/study notes: if RNG is unavailable or image placement is fixed, KASLR is disabled globally; `check_image_region()` specifically detects bootloaders that mishandle BSS coverage; fallback may execute in place only if alignment and allocation-limit checks pass.

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.c`
- Purpose: LoongArch-specific kernel image relocation and entrypoint calculation helpers.
- Important symbols/config: `efi_relocate_kernel()`, `handle_kernel_image()`, `kernel_entry_address()`, external `kernel_asize/kernel_fsize/kernel_entry`.
- Dependencies: low allocator, cache sync hook, preferred-address macro, LoongArch image metadata.
- Integration role: prepares a verbatim relocated kernel image for the LoongArch EFI boot path and computes runtime entry offset relative to relocated base.
- Risks/study notes: relocation does not apply relocations, it only copies bytes; preferred-address allocation is attempted first, then low allocation above minimum.

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch-stub.h`
- Purpose: tiny header exporting `kernel_entry_address()` for LoongArch stub consumers.
- Important symbols/config: declaration only.
- Dependencies: `efi_loaded_image_t`.
- Integration role: lets `loongarch.c` call either the weak default or the relocation-aware override from `loongarch-stub.c`.
- Risks/study notes: no additional logic; important only because entrypoint derivation differs between zboot-like and normal images.

## `sources/bpf-next/drivers/firmware/efi/libstub/loongarch.c`
- Purpose: LoongArch EFI boot implementation: runtime-map setup, boot-services exit, direct-map CSR setup, and jump to kernel.
- Important symbols/config: `check_platform_features()`, `efi_cache_sync_image()`, `exit_boot_func()`, weak `kernel_entry_address()`, `efi_boot_kernel()`.
- Dependencies: `efi_alloc_virtmap()`, `efi_get_virtmap()`, `efi_exit_boot_services()`, runtime `set_virtual_address_map`, LoongArch CSR writes.
- Integration role: arch-specific handoff after common stub prep; unlike FDT path, it passes `(efi, cmdline, systab)` directly to a typed kernel entry.
- Risks/study notes: return value of `set_virtual_address_map()` is ignored; `efi_novamap` is forcibly cleared before EBS, so this path always tries to install runtime mappings.

## `sources/bpf-next/drivers/firmware/efi/libstub/mem.c`
- Purpose: EFI memory-map retrieval and page-allocation/free helpers for the stub.
- Important symbols/config: `efi_get_memory_map()`, `efi_allocate_pages()`, `efi_free()`, `efi_low_alloc_above()`.
- Dependencies: boot services `get_memory_map`, `allocate_pool`, `allocate_pages`, `free_pages`; config-table installation for boot memmap; soft-reserve policy.
- Integration role: foundational allocator layer used by initrd loading, FDT allocation, relocation, random allocation, and EBS sequencing.
- Risks/study notes: `efi_get_memory_map()` optionally installs a config table before final `get_memory_map()` because table installation itself may perturb the map; low allocation skips hot-pluggable and soft-reserved memory.

## `sources/bpf-next/drivers/firmware/efi/libstub/pci.c`
- Purpose: disable bus mastering on PCI bridges during early boot when requested, to reduce DMA risks before the OS is fully in control.
- Important symbols/config: `efi_pci_disable_bridge_busmaster()`.
- Dependencies: EFI PCI I/O protocol, PCI config register offsets/classes, handle iteration helpers.
- Integration role: invoked from `efi_exit_boot_services()` path when `efi_disable_pci_dma` is enabled.
- Risks/study notes: deliberately skips bus 0 devices and VGA controllers to preserve framebuffer access; disconnects controllers before disabling bridge bus mastering.

## `sources/bpf-next/drivers/firmware/efi/libstub/primary_display.c`
- Purpose: allocate/free a `sysfb_display_info` block and publish it through an EFI configuration table.
- Important symbols/config: `__alloc_primary_display()`, `free_primary_display()`, `LINUX_EFI_PRIMARY_DISPLAY_TABLE_GUID`.
- Dependencies: pool allocation and config-table installation.
- Integration role: fallback mechanism for sharing primary display data with the kernel when direct symbol linkage is unavailable, especially zboot/decompressor scenarios.
- Risks/study notes: allocation uses `EFI_ACPI_RECLAIM_MEMORY` so the table survives into the kernel; free path removes the config table first.

## `sources/bpf-next/drivers/firmware/efi/libstub/printk.c`
- Purpose: UTF-8/UTF-16 console output and EFI-stub-local `printk` formatting gate by log level.
- Important symbols/config: `efi_loglevel`, `efi_char16_puts()`, `efi_puts()`, `efi_printk()`, `utf8_to_utf32()`.
- Dependencies: simple text output protocol, `vsnprintf`, kernel loglevel prefix helpers.
- Integration role: common diagnostics layer used across the stub before the normal kernel console exists.
- Risks/study notes: messages above 255 bytes are truncated with an explicit marker; newline translation inserts CR before LF for EFI console compatibility.

## `sources/bpf-next/drivers/firmware/efi/libstub/random.c`
- Purpose: obtain random bytes from EFI RNG and construct/publish a persistent Linux EFI random-seed config table.
- Important symbols/config: local `efi_rng_protocol_t`, `efi_get_random_bytes()`, `efi_random_get_seed()`.
- Dependencies: RNG protocol, EFI variable services (`RandomSeed`), config-table lookup/install, memory wiping helpers.
- Integration role: feeds kernel entropy initialization and supports seed chaining from prior boot stages or EFI variables.
- Risks/study notes: concatenates current RNG output, nonvolatile variable seed, and prior config-table seed; aggressively wipes buffers on failure/supersession; handles raw-algorithm unsupported by falling back to any available RNG.

## `sources/bpf-next/drivers/firmware/efi/libstub/randomalloc.c`
- Purpose: pick a random suitable physical allocation slot from EFI conventional memory.
- Important symbols/config: `get_entry_num_slots()`, `MD_NUM_SLOTS(md)`, `efi_random_alloc()`.
- Dependencies: memory map retrieval, alignment helpers, `ilog2`, soft-reserve policy, direct `allocate_pages`.
- Integration role: used by KASLR and zboot image placement to randomize physical load addresses within firmware-reported memory.
- Risks/study notes: reuses `virt_addr` field of memory descriptors as temporary slot storage; prefers mirrored (`EFI_MEMORY_MORE_RELIABLE`) memory if any exists; `random_seed==0` degenerates to first-slot behavior.

## `sources/bpf-next/drivers/firmware/efi/libstub/riscv-stub.c`
- Purpose: RISC-V kernel-image sizing/relocation helpers and instruction-cache sync.
- Important symbols/config: `stext_offset()`, `handle_kernel_image()`, `efi_icache_sync()`.
- Dependencies: linker symbols `_start/_edata/_end/__init_text_end`, KASLR relocation helpers.
- Integration role: prepares relocated image for the RISC-V EFI boot path and tells `riscv.c` where the true text entry lies when embedded in a PE/COFF wrapper.
- Risks/study notes: `stext_offset()` is necessary because the EFI file header is not part of the in-memory loaded image when built into the kernel proper.

## `sources/bpf-next/drivers/firmware/efi/libstub/riscv.c`
- Purpose: RISC-V EFI boot implementation: discover boot hartid and jump into the kernel with MMU off.
- Important symbols/config: `hartid`, `get_boot_hartid_from_fdt()`, `get_boot_hartid_from_efi()`, `check_platform_features()`, weak `stext_offset()`, `efi_enter_kernel()`.
- Dependencies: RISC-V boot protocol, DT config table, libfdt, CSR access.
- Integration role: arch handoff endpoint for the common FDT-based stub flow.
- Risks/study notes: hartid discovery falls back from EFI protocol to `/chosen/boot-hartid`; wrong or missing hartid makes boot unsupported; `efi_enter_kernel()` assumes the standard RISC-V register contract (`a0=hartid`, `a1=fdt`).

## `sources/bpf-next/drivers/firmware/efi/libstub/secureboot.c`
- Purpose: determine effective Secure Boot mode, including shim override handling.
- Important symbols/config: `efi_get_secureboot()`, shim GUID/name `MokSBStateRT`.
- Dependencies: generic secureboot mode helper `efi_get_secureboot_mode()`, EFI variable services.
- Integration role: gates unsafe stub features like command-line DTB loading and propagates secure-boot status into boot params.
- Risks/study notes: treats inability to determine state as security-sensitive and reports unknown; honors shim insecure mode only for non-volatile-cleared runtime variable state.

## `sources/bpf-next/drivers/firmware/efi/libstub/skip_spaces.c`
- Purpose: minimal `skip_spaces()` helper.
- Important symbols/config: single function returning first non-space character.
- Dependencies: `isspace()`.
- Integration role: used by command-line parsing in early stub code.
- Risks/study notes: tiny helper, but part of keeping libstub self-contained.

## `sources/bpf-next/drivers/firmware/efi/libstub/smbios.c`
- Purpose: fetch SMBIOS records through the EFI SMBIOS protocol and walk SMBIOS string tables.
- Important symbols/config: local `efi_smbios_protocol_t`, `efi_get_smbios_record()`, `__efi_get_smbios_string()`.
- Dependencies: SMBIOS protocol, string handling.
- Integration role: used by platform-quirk code such as Apple product matching.
- Risks/study notes: string lookup trusts SMBIOS record formatting and stops on malformed empty-string sequences.

## `sources/bpf-next/drivers/firmware/efi/libstub/string.c`
- Purpose: compact string/numeric conversion helpers needed inside the stub.
- Important symbols/config: `strlen`, `strnlen`, `strstr`, `strcmp`, `strncmp`, `simple_strtoull`, `simple_strtol`, optional `strrchr`/`memchr`.
- Dependencies: basic ctype/string/memcmp helpers.
- Integration role: self-hosted libc subset for early EFI code.
- Risks/study notes: `simple_strtoull()` supports base autodetection but only straightforward numeric parsing; optional pieces are gated by `EFI_HAVE_*` and `CONFIG_EFI_PARAMS_FROM_FDT`.

## `sources/bpf-next/drivers/firmware/efi/libstub/systable.c`
- Purpose: defines the global `efi_system_table` pointer for stub builds that do not override it elsewhere.
- Important symbols/config: `const efi_system_table_t *efi_system_table`.
- Dependencies: none beyond headers.
- Integration role: shared global anchor used by wrapper macros and most stub helpers.
- Risks/study notes: x86 supplies its own definition, so this file is for the common/non-x86 cases.

## `sources/bpf-next/drivers/firmware/efi/libstub/tpm.c`
- Purpose: enable reset-attack mitigation and retrieve TPM/CC event logs into Linux EFI config tables.
- Important symbols/config: `efi_enable_reset_attack_mitigation()`, `efi_retrieve_eventlog()`, `efi_retrieve_tcg2_eventlog()`.
- Dependencies: EFI variable services, TPM2/CC measurement protocols, final-events tables, TPM event-log size decoders.
- Integration role: preserves firmware measurement logs for later kernel/user-space consumers and sets reboot-time RAM wiping requests when configured.
- Risks/study notes: event-log size calculation for TCG2 depends on parsing variable-length entries correctly; retrieval silently exits if protocols or logs are unavailable.

## `sources/bpf-next/drivers/firmware/efi/libstub/unaccepted_memory.c`
- Purpose: create and maintain the EFI unaccepted-memory bitmap/config table and accept memory ranges on demand.
- Important symbols/config: global `unaccepted_table`, `allocate_unaccepted_bitmap()`, `process_unaccepted_memory()`, `accept_memory()`.
- Dependencies: EFI config tables, bitmap helpers, arch hook `arch_accept_memory()`.
- Integration role: bridges EFI `EFI_UNACCEPTED_MEMORY` descriptors to later kernel acceptance logic, especially for confidential-computing style memory acceptance.
- Risks/study notes: bitmap tracks memory at `EFI_UNACCEPTED_UNIT_SIZE` granularity only, so small/unaligned edges are accepted eagerly; code assumes config table version 1.

## `sources/bpf-next/drivers/firmware/efi/libstub/vsprintf.c`
- Purpose: compact formatting engine backing stub logging and command-line conversion.
- Important symbols/config: `vsnprintf()`, `snprintf()`, integer formatting helpers, wide-string UTF-16 to UTF-8 emission.
- Dependencies: ctype/string helpers and local UTF conversion.
- Integration role: required by `efi_printk()` and other stub code that cannot rely on full kernel `vsnprintf`.
- Risks/study notes: only supports a limited format subset (`c,s,o,p,x,X,d,i,u` with common flags/qualifiers); invalid format specifiers abort remaining formatting.

## `sources/bpf-next/drivers/firmware/efi/libstub/x86-5lvl.c`
- Purpose: x86_64 helper for toggling 5-level paging in EFI stub context.
- Important symbols/config: `efi_no5lvl`, `efi_setup_5level_paging()`, `efi_5level_switch()`, trampoline buffer `la57_toggle`.
- Dependencies: CPUID/CR4/GDT helpers, low 32-bit-addressable allocation, trampoline symbols from assembly, memory-protection adjustment.
- Integration role: lets x86 stub honor `no5lvl` or enable LA57 before entering the decompressed kernel.
- Risks/study notes: switching must happen in 32-bit mode with paging off, which is why the trampoline and temporary page tables must be below 4 GiB.

## `sources/bpf-next/drivers/firmware/efi/libstub/x86-stub.c`
- Purpose: full x86 EFI stub entry flow: boot-params creation, option parsing, decompression, initrd/graphics/PCI/quirks/setup_data population, E820 creation, boot-services exit, SEV and 5-level paging handoff.
- Important symbols/config: `efi_stub_entry()`, `efi_pe_entry()`, optional handover entries; helpers for PCI ROM preservation, Apple properties, SMBIOS parsing, memory-range protection, unaccepted memory, decompression, E820 setup, reboot exit.
- Dependencies: large set of x86 headers/macros, decompressor, SEV/SNP helpers, EFI DXE/memory-attribute protocols, many libstub helpers.
- Integration role: x86’s main EFI boot implementation, much richer than the generic FDT path because it must fabricate `boot_params` and x86-specific setup data.
- Risks/study notes: `parse_options()` disables physical KASLR when `mem=`/`memmap=`/`hugepages=` appear; Apple firmware detection hinges on SMBIOS/product strings and vendor string match; `exit_boot()` must preallocate extended E820 storage because no allocation is allowed after final map fetch.

## `sources/bpf-next/drivers/firmware/efi/libstub/x86-stub.h`
- Purpose: x86 stub declarations for trampoline symbols and memory-protection / 5-level paging helpers.
- Important symbols/config: `trampoline_32bit_src`, `trampoline_ljmp_imm_offset`, `efi_adjust_memory_range_protection()`, `efi_setup_5level_paging()`, `efi_5level_switch()`.
- Dependencies: x86_64 conditional compilation.
- Integration role: small interface layer between C stub code and architecture-specific low-level helpers.
- Risks/study notes: non-64-bit builds stub out LA57 helpers to no-ops.

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-gzip.c`
- Purpose: gzip decompressor backend for EFI zboot images.
- Important symbols/config: embedded inflate sources, static `stream`, `efi_zboot_decompress_init()`, `efi_zboot_decompress()`, `_gzdata_start/_gzdata_end`, `payload_size`.
- Dependencies: zlib inflate workspace and raw DEFLATE stream handling.
- Integration role: selected backend for `zboot.c` when payload compression is gzip.
- Risks/study notes: assumes fixed 10-byte gzip header and no recorded filename; frees workspace on both success and failure paths.

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-decompress-zstd.c`
- Purpose: zstd decompressor backend for EFI zboot images.
- Important symbols/config: workspace globals `wksp_size`/`wksp`, `efi_zboot_decompress_init()`, `efi_zboot_decompress()`.
- Dependencies: zstd decompressor context/workspace APIs and embedded payload symbols.
- Integration role: alternative backend used by `zboot.c` for zstd-compressed payloads.
- Risks/study notes: input length subtracts 4 trailing bytes from payload blob; error reporting uses `zstd_get_error_code()`.

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot-header.S`
- Purpose: hand-written DOS/PE header plus zboot metadata for compressed EFI kernel images.
- Important symbols/config: `__efistub_efi_zboot_header`, DOS signature, `"zimg"` image tag, payload offset/size fields, PE optional header, section table, optional `.sbat` and debug directory entries.
- Dependencies: `linux/pe.h`, build-time macros like `COMP_TYPE`, `MACHINE_TYPE`, `ZBOOT_EFI_PATH`, SBAT config.
- Integration role: makes the compressed image a valid EFI application while also carrying decompressor/payload metadata consumed by the stub.
- Risks/study notes: layout-sensitive assembly; section/file offsets and optional debug/SBAT entries must stay consistent with linker symbols and tooling expectations.

## `sources/bpf-next/drivers/firmware/efi/libstub/zboot.c`
- Purpose: EFI entry for compressed kernel images: parse cmdline, allocate target image memory, decompress payload, then run shared stub logic.
- Important symbols/config: `efi_zboot_entry()`, `alloc_preferred_address()`, weak `efi_cache_sync_image()`, `alloc_primary_display()`.
- Dependencies: loaded-image protocol, command-line handler, decompressor backend, random allocator/RNG, shared `efi_stub_common()`.
- Integration role: bridges zboot image format to the normal stub flow after decompression.
- Risks/study notes: if no preferred address is available, physical KASLR depends on RNG and `efi_nokaslr`; image buffer is freed on return, so successful paths must transfer control before that matters.

## `sources/bpf-next/drivers/firmware/efi/memattr.c`
- Purpose: reserve, validate, and apply the EFI Memory Attributes table to runtime mappings inside the kernel proper.
- Important symbols/config: `efi_memattr_init()`, `entry_is_valid()`, `efi_memattr_apply_permissions()`, global `efi_mem_attr_table`.
- Dependencies: early/mid boot memory mapping APIs, EFI memmap iteration, memblock reservation, arch-provided permission setter callback.
- Integration role: post-stub runtime hardening path that tightens permissions on EFI runtime regions according to firmware-provided per-range attributes.
- Risks/study notes: rejects suspicious descriptor sizes and huge entry counts; validation cross-checks each attributes-table entry against the runtime EFI memory map and current virtual-address installation.

## `sources/bpf-next/drivers/firmware/efi/memmap.c`
- Purpose: common kernel-side EFI memory-map mapping/unmapping helpers for early and late boot.
- Important symbols/config: `__efi_memmap_init()`, `efi_memmap_init_early()`, `efi_memmap_unmap()`, `efi_memmap_init_late()`.
- Dependencies: early_memremap/memremap, global `efi.memmap`, EFI flags.
- Integration role: canonicalizes the EFI memory map into `efi.memmap`, first via scarce early mappings and later via persistent vmalloc-backed mappings.
- Risks/study notes: late init assumes early init already supplied descriptor size/version; early mapping must be explicitly unmapped to free fixmap resources.

## `sources/bpf-next/drivers/firmware/efi/mokvar-table.c`
- Purpose: validate EFI MOK variable config table early, map it later, expose entries to kernel code and sysfs.
- Important symbols/config: `efi_mokvar_table_init()`, `efi_mokvar_entry_next()`, `efi_mokvar_entry_find()`, `efi_mokvar_sysfs_init()`, `efi_mokvar_sysfs_read()`.
- Dependencies: EFI memmap lookup/reservation, early_memremap/memremap, sysfs/kobject/bin_attribute, capability checks.
- Integration role: gives the kernel a robust alternative to volatile EFI variables for Machine Owner Key state passed by bootloaders.
- Risks/study notes: table has no global header, so validation walks variable-sized entries until a null sentinel; sysfs reads are gated by `CAP_SYS_ADMIN`.

## `sources/bpf-next/drivers/firmware/efi/ovmf-debug-log.c`
- Purpose: expose an OVMF firmware debug ring buffer through sysfs.
- Important symbols/config: `ovmf_log_probe()`, header magic constants, `ovmf_log_read()`, `ovmf_log_bin_attr`.
- Dependencies: `memremap`, `efi_kobj`, sysfs binary attributes.
- Integration role: optional firmware-debug visibility for OVMF-based environments once a config-table/physical address is known elsewhere.
- Risks/study notes: reader handles wraparound via `head_off`/`tail_off`; only basic magic/header validation is performed before mapping full buffer.

## `sources/bpf-next/drivers/firmware/efi/rci2-table.c`
- Purpose: validate and export Dell Runtime Configuration Interface Table v2 to `/sys/firmware/efi/tables/rci2`.
- Important symbols/config: `rci2_table_phys`, `efi_rci2_sysfs_init()`, local header struct and checksum helper, `BIN_ATTR_SIMPLE_ADMIN_RO(rci2)`.
- Dependencies: `memremap`, sysfs/kobject, EFI table address discovered earlier.
- Integration role: kernel-side table exposure for user-space tooling consuming RCI2 firmware data.
- Risks/study notes: verifies signature, nonzero length, and 16-bit checksum before sysfs registration; uses `late_initcall`.

## `sources/bpf-next/drivers/firmware/efi/reboot.c`
- Purpose: EFI runtime reset/poweroff implementation and shutdown-handler registration.
- Important symbols/config: `efi_reboot()`, weak `efi_poweroff_required()`, `efi_power_off()`, `efi_shutdown_init()`, global quirk `efi_reboot_quirk_mode`.
- Dependencies: EFI runtime `reset_system`, capsule-update reset requirements, sys-off framework.
- Integration role: kernel reboot/poweroff path when EFI runtime reset support is available.
- Risks/study notes: capsule updates can force a different reset mode than requested; poweroff handler is only registered when the platform says it is required.

## `sources/bpf-next/drivers/firmware/efi/riscv-runtime.c`
- Purpose: enable EFI runtime services on RISC-V by remapping runtime regions and switching into an EFI-specific page table around calls.
- Important symbols/config: `efi_virtmap_init()`, `riscv_enable_runtime_services()`, `arch_efi_call_virt_setup()/teardown()`, `riscv_dmi_init()`.
- Dependencies: EFI memmap remap, `efi_create_mapping()`, `efi_memattr_apply_permissions()`, MM context switching, DMI setup.
- Integration role: kernel runtime half of the RISC-V EFI story, consuming the virtual addresses installed by the stub.
- Risks/study notes: runtime services are disabled if any runtime descriptor has `virt_addr == U64_MAX`; soft-reserved EFI memory is also surfaced into the iomem resource tree.

## `sources/bpf-next/drivers/firmware/efi/runtime-wrappers.c`
- Purpose: serialize EFI runtime service calls and execute them from a workqueue with arch-specific virtual-map setup/teardown.
- Important symbols/config: `efi_queue_work`/`__efi_queue_work()`, global `efi_rts_work`, `efi_runtime_lock`, `efi_call_rts()`, `efi_native_runtime_setup()`, per-service `virt_efi_*` wrappers.
- Dependencies: workqueues, completions, semaphore serialization, `arch_efi_call_virt*()` hooks, global `efi.runtime`.
- Integration role: main runtime-services invocation layer used after boot; enforces UEFI reentrancy constraints and provides both blocking and limited nonblocking variants.
- Risks/study notes: effectively one global lock for all runtime services; IRQ flag corruption is detected and taints the kernel; reset-system uses a direct locked path because it does not return normally.
