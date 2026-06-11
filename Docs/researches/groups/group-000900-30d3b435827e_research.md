## `sources/bpf-next/arch/x86/Kconfig`
- Purpose: top-level x86 architecture configuration for both 32-bit and 64-bit kernels; defines architecture identity (`X86`, `X86_32`, `X86_64`), selects common infrastructure, and exposes major platform, boot, memory, mitigation, virtualization, and compatibility options.
- Important symbols/configuration: `64BIT`, `X86_32`, `X86_64`, `X86`; large select matrix for arch capabilities (`HAVE_EBPF_JIT`, `ARCH_WANT_DEFAULT_BPF_JIT`, tracing, objtool, KASLR, KEXEC, EFI, CPU mitigations); CPU and platform toggles such as `SMP`, `X86_X2APIC`, `X86_FRED`, `AMD_MEM_ENCRYPT`, `NUMA`, `IA32_EMULATION`, `X86_X32_ABI`.
- Dependencies/integration: fans out into `arch/x86/xen/Kconfig`, `arch/x86/Kconfig.cpu`, `arch/x86/events/Kconfig`, `kernel/Kconfig.hz`, `drivers/*/Kconfig`, `arch/x86/kvm/Kconfig`, `arch/x86/Kconfig.cpufeatures`, and `arch/x86/Kconfig.assembler`; many build-time feature tests use compiler/binutils probes (`cc-option`, assembler tests, objcopy checks).
- Integration role: this file is the policy layer that decides which x86 boot code, memory layout, unwinders, mitigations, EFI paths, hypervisor code, and binary ABI compatibility code become part of the build.
- Risks: heavy use of `select` can silently force subsystems on; many options alter ABI/boot expectations (`VMSPLIT_*`, `MODIFY_LDT_SYSCALL`, `X86_VSYSCALL_EMULATION`, `EFI_MIXED`, `RELOCATABLE`, `RANDOMIZE_BASE`); security/perf tradeoffs are explicit in mitigation and TSX options; several options are legacy-only but still widen attack surface.
- Study notes: pay attention to config chains tied to boot/compressed code in this subset: `EFI`, `RANDOMIZE_BASE`, `RANDOMIZE_MEMORY`, `AMD_MEM_ENCRYPT`, `INTEL_TDX_GUEST`, `UNACCEPTED_MEMORY`, `X86_NEED_RELOCS`, `EARLY_PRINTK`, `UNWINDER_ORC`, `CPU_MITIGATIONS`.

## `sources/bpf-next/arch/x86/Kconfig.debug`
- Purpose: x86-specific debugging and diagnostics Kconfig for early console, TLB/IOMMU debugging, instruction decoder selftests, entry-path checks, unwinders, and port-I/O delay behavior.
- Important symbols/configuration: `EARLY_PRINTK`, `EARLY_PRINTK_DBGP`, `EARLY_PRINTK_USB_XDBC`, `EFI_PGT_DUMP`, `DEBUG_TLBFLUSH`, `IOMMU_DEBUG`, `X86_DECODER_SELFTEST`, `DEBUG_ENTRY`, `X86_DEBUG_FPU`; unwinder choice among `UNWINDER_ORC`, `UNWINDER_FRAME_POINTER`, `UNWINDER_GUESS`.
- Dependencies/integration: depends on broader x86 config like `EFI`, `GART_IOMMU`, `INSTRUCTION_DECODER`, `X86_LOCAL_APIC`, `DEBUG_KERNEL`; `UNWINDER_ORC` selects `OBJTOOL`, directly affecting arch build behavior in `arch/x86/Makefile`.
- Integration role: gates extra boot/debug features used by early boot and postmortem tooling, and chooses the stack unwinder strategy used across crashes, perf, lockdep, livepatch, and `/proc/*/stack`.
- Risks: many options add runtime overhead or unsafe production behavior (`EARLY_PRINTK*`, `IOMMU_DEBUG`, `CPA_DEBUG`, `DEBUG_ENTRY`); the unwinder choice changes reliability/performance/memory usage materially.
- Study notes: `X86_DECODER_SELFTEST` is consumed in `arch/x86/Makefile` to run `arch/x86/tools posttest` during `bzImage` build; unwinder selection also influences generated headers and ORC hash generation.

## `sources/bpf-next/arch/x86/Makefile`
- Purpose: architecture-wide build rules for x86, covering toolchain flags, 32/64-bit split, retpoline/rethunk/IBT flags, linker behavior, generated headers, and top-level boot image targets.
- Important symbols/configuration: `RETPOLINE_CFLAGS`, `RETHUNK_CFLAGS`, `REALMODE_CFLAGS`, `BITS`, `UTS_MACHINE`, `PADDING_CFLAGS`, `KBUILD_IMAGE`, `cpufeaturemasks.hdr`; `CONFIG_MITIGATION_*`, `CONFIG_X86_KERNEL_IBT`, `CONFIG_X86_32`, `CONFIG_X86_64`, `CONFIG_X86_NEED_RELOCS`, `CONFIG_UNWINDER_ORC`.
- Dependencies/integration: includes `arch/x86/Makefile_32.cpu`; builds `arch/x86/tools` helpers (`relocs`, `vdso2c`), syscall tables, generated feature-mask header, ORC hash header, and delegates compressed boot build to `arch/x86/boot`.
- Integration role: this is the main glue between Kconfig policy and the actual compiler/linker invocation for kernel, boot stub, real-mode code, Rust target settings, and final `bzImage`.
- Risks: toolchain-dependent flags are security critical and can hard-fail build (`checkbin` for retpoline); x86_64 build assumptions like `-mno-red-zone`, `-mcmodel=kernel`, 2MB link alignment, and IBT jump-table suppression must remain consistent with assembly/startup code.
- Study notes: generated `cpufeaturemasks.h` comes from `cpufeatures.h` plus `.config`; `bzImage` optionally runs decoder posttests; `archclean` removes both `arch/i386` and `arch/x86_64` output trees.

## `sources/bpf-next/arch/x86/boot/Makefile`
- Purpose: build logic for the 16-bit/real-mode boot stub, setup binary, compressed kernel wrapper, and legacy image formats (`fdimage`, `hdimage`, `isoimage`).
- Important symbols/configuration: `setup-y` object list, `SVGA_MODE`, `mkcpustr`, `zoffset.h`, `setup.elf`, `setup.bin`, `bzImage`; `CONFIG_X86_APM_BOOT` adds `apm.o`.
- Dependencies/integration: consumes `REALMODE_CFLAGS` from parent arch Makefile, builds `compressed/vmlinux`, generates `cpustr.h` via host tool, extracts compressed-kernel symbol offsets via `nm`+`sed`, and concatenates `setup.bin` with `vmlinux.bin` to form `bzImage`.
- Integration role: turns real-mode bootstrap code plus protected/long-mode decompressor into bootable x86 images and optionally packages them into media/ISO artifacts via `genimage.sh`.
- Risks: object link order matters for video probing (`video-vga.o` before `video-vesa.o` before `video-bios.o`); `bzImage` is created by raw concatenation, so setup/compressed image formats and size assumptions are brittle.
- Study notes: `zoffset.h` exports symbols like `startup_32`, `input_data`, `_end`, etc. from the compressed kernel for real-mode header code; external tools like `syslinux` and possibly OVMF are assumed for image generation.

## `sources/bpf-next/arch/x86/boot/a20.c`
- Purpose: enables the A20 line in early boot so memory above 1MB is addressable correctly.
- Important symbols/configuration: `empty_8042()`, `a20_test()`, `enable_a20_bios()`, `enable_a20_kbc()`, `enable_a20_fast()`, `enable_a20()`; constants `A20_TEST_ADDR`, `A20_ENABLE_LOOPS`, `MAX_8042_LOOPS`.
- Dependencies/integration: uses `boot.h` primitives for segmented memory access (`set_fs`, `set_gs`, `rdfs32`, `rdgs32`, `wrfs32`), port I/O, BIOS interrupt calling, and delay loops.
- Integration role: part of the real-mode boot path before entering protected mode; it probes existing A20 state and falls back across BIOS, keyboard controller, and port `0x92`.
- Risks: early hardware-facing code with timing assumptions; repeated writes to legacy controller ports can fail or hang on unusual firmware; uses a low-memory aliasing test that assumes the chosen vector location is safe.
- Study notes: the implementation is defensive: test first, then BIOS, then KBC if present, then fast A20; `empty_8042()` treats persistent `0xff` status as likely “no KBC present”.

## `sources/bpf-next/arch/x86/boot/apm.c`
- Purpose: probes for and records APM BIOS information into `boot_params`.
- Important symbols/configuration: `query_apm_bios()`, `boot_params.apm_bios_info.*`; BIOS calls use INT `0x15`, AH `0x53`.
- Dependencies/integration: relies on `struct biosregs`, `initregs()`, and `intcall()` from `boot.h`; compiled into setup only when `CONFIG_X86_APM_BOOT`.
- Integration role: collects APM segments/offsets and flags for later kernel consumption on 32-bit APM-capable boots.
- Risks: depends on buggy legacy BIOS interfaces; code writes some output fields before checking carry on the connect call, so callers must trust the final return value, not partial contents.
- Study notes: performs installation check, disconnect, 32-bit connect, then re-checks installation because some BIOSes expose different flags after connect.

## `sources/bpf-next/arch/x86/boot/bioscall.S`
- Purpose: assembly “glove box” wrapper around BIOS interrupts that saves/restores full register state and copies register frames in/out of C structs.
- Important symbols/configuration: exported `intcall`; self-modified `INT` opcode at label `3`; 44-byte register frame copy.
- Dependencies/integration: matches `struct biosregs` layout in `boot.h`; used by real-mode C code such as A20/APM/video/memory probing.
- Integration role: isolates fragile BIOS side effects and provides a uniform C-callable BIOS interrupt interface.
- Risks: relies on exact stack/register layout and 16-bit execution mode; self-modifying code means code placement/execution assumptions matter; any drift between assembly frame order and `struct biosregs` is catastrophic.
- Study notes: it restores `ds`/`es` to `cs` after the interrupt to re-establish boot C environment invariants, then optionally copies output state into caller-provided storage.

## `sources/bpf-next/arch/x86/boot/bitops.h`
- Purpose: tiny boot-only bit operations implementation, avoiding the full kernel bitops header.
- Important symbols/configuration: `constant_test_bit()`, `variable_test_bit()`, `test_bit()`, `set_bit()`; `_LINUX_BITOPS_H` is pre-defined to block normal kernel bitops inclusion.
- Dependencies/integration: uses `linux/types.h` and `asm/asm.h`; assembly uses `btl`/`btsl`.
- Integration role: shared utility for early boot code where only minimal inline bit operations are needed.
- Risks: 32-bit word assumptions are explicit (`u32 *`, `nr >> 5`); no memory barriers or atomic semantics beyond raw instruction behavior.
- Study notes: `test_bit()` uses `__builtin_constant_p()` to select a constant-foldable pure-C path versus inline asm.

## `sources/bpf-next/arch/x86/boot/boot.h`
- Purpose: central interface header for real-mode boot code, defining low-level helpers, externs, segmented memory accessors, heap management, BIOS register layout, and function prototypes.
- Important symbols/configuration: `boot_params`, `hdr`, `io_delay()`, FS/GS read-write helpers, `memcmp_fs/gs`, heap macros `GET_HEAP`/`RESET_HEAP`, `struct biosregs`, command-line helpers, early boot subsystem prototypes.
- Dependencies/integration: includes `asm/setup.h`, `asm/asm.h`, `bitops.h`, `ctype.h`, `cpuflags.h`, `io.h`; consumed across nearly all files under `arch/x86/boot/`.
- Integration role: establishes the constrained runtime ABI for setup code, including segmentation tricks used to access low memory and the boot parameter block.
- Risks: many helpers assume absolute pointers below 1MB or real-mode segment rules; heap management is bump-only with no bounds enforcement besides `heap_free()`.
- Study notes: `cmdline_find_option*()` wrappers intentionally reject command-line pointers at or above `0x100000`, because setup code cannot safely access them there.

## `sources/bpf-next/arch/x86/boot/cmdline.c`
- Purpose: minimal early-boot command-line parser for real-mode setup.
- Important symbols/configuration: `__cmdline_find_option()`, `__cmdline_find_option_bool()`, simple state machines for word scanning, `myisspace()`.
- Dependencies/integration: uses FS-segment access via `set_fs()` and `rdfs8()` from `boot.h`; wrapped by inline accessors in `boot.h` and reused by compressed boot via textual inclusion.
- Integration role: lets setup and compressed boot read boot arguments before the full kernel parser is available.
- Risks: bounded to a 64KB segment window (`cptr < 0x10000`); boolean parser returns `-1` for missing cmdline pointer but `0` for not found, so callers must distinguish semantics carefully.
- Study notes: for key/value options, last occurrence wins because it continues scanning and overwrites buffer/length on later matches.

## `sources/bpf-next/arch/x86/boot/compressed/Makefile`
- Purpose: builds the PIE compressed-kernel decompressor binary and packages the compressed payload (`piggy.S`) in the selected compression format.
- Important symbols/configuration: `KBUILD_CFLAGS` with `-fPIE`, `-ffreestanding`, `-fshort-wchar`; `vmlinux-objs-y`, `vmlinux-libs-*`, `mkpiggy`, `vmlinux.relocs`, `suffix-*` compression selection.
- Dependencies/integration: links boot decompressor objects, optional EFI stub library, startup library, SEV/TDX/ACPI/KASLR pieces, and `arch/x86/tools/relocs`; generates `../voffset.h` from linked `vmlinux`.
- Integration role: converts the uncompressed kernel ELF plus relocations into a compressed payload and builds the position-independent decompressor executable that unpacks it at boot.
- Risks: PIE/no-dynamic-linker/noexecstack assumptions are essential to early execution; generated relocation tables are appended to the payload and must stay synchronized with relocation handling in `misc.c`.
- Study notes: `sev-handle-vc.o` needs an include path into generated `arch/x86/lib` artifacts; `LDFLAGS_vmlinux` force-includes EFI entrypoints when `CONFIG_EFI_STUB=y`.

## `sources/bpf-next/arch/x86/boot/compressed/acpi.c`
- Purpose: early ACPI discovery for the compressed boot environment, primarily locating the RSDP and, when enabled, extracting SRAT-based immovable memory regions for KASLR/hotremove constraints.
- Important symbols/configuration: `get_rsdp_addr()`, `bios_get_rsdp_addr()`, `efi_get_rsdp_addr()`, `scan_mem_for_rsdp()`, `count_immovable_mem_regions()`, global `immovable_mem[MAX_NUMNODES*2]`.
- Dependencies/integration: uses `efi.c` helpers, `boot_params_ptr`, command-line parsing, ACPI structure definitions from included headers, and conditional `CONFIG_RANDOMIZE_BASE && CONFIG_MEMORY_HOTREMOVE`.
- Integration role: feeds `boot_params_ptr->acpi_rsdp_addr` in `misc.c` and provides immovable-memory data consumed by compressed `kaslr.c`.
- Risks: raw physical memory walking and unchecked table pointers rely on firmware correctness; too many immovable regions aborts the feature; command-line `acpi=off` and `acpi=rsdt` materially alter behavior.
- Study notes: EFI lookup prefers `ACPI_20_TABLE_GUID`, then falls back to the older GUID; SRAT parsing only records non-hotpluggable memory affinity entries.

## `sources/bpf-next/arch/x86/boot/compressed/cmdline.c`
- Purpose: adapts the generic early command-line parser to the compressed-boot environment, including extended 64-bit command-line pointers.
- Important symbols/configuration: local `fs` emulation, inclusion of `../cmdline.c`, `get_cmd_line_ptr()`, exported `cmdline_find_option()` and `cmdline_find_option_bool()`.
- Dependencies/integration: depends on `boot_params_ptr` from `misc.h`; combines `hdr.cmd_line_ptr` and `ext_cmd_line_ptr`.
- Integration role: shared parser surface for compressed ACPI, KASLR, mem_encrypt, and other early decompressor features.
- Risks: direct pointer dereference instead of segmented access means it assumes the command line is already identity-accessible in the decompressor environment.
- Study notes: this wrapper is one reason `initialize_identity_maps()` in `ident_map_64.c` explicitly maps the command-line region.

## `sources/bpf-next/arch/x86/boot/compressed/cpuflags.c`
- Purpose: thin compressed-boot wrapper exposing CPU feature testing.
- Important symbols/configuration: `has_cpuflag(int flag)`, textual inclusion of `../cpuflags.c`.
- Dependencies/integration: depends on the boot CPU flag cache and `test_bit()`; used by compressed boot code needing feature checks without duplicating cpuflag logic.
- Integration role: preserves a consistent CPU-feature query API between setup and compressed stages.
- Risks: hidden dependency on `get_cpuflags()` side effects/population; repeated calls always refresh flags.
- Study notes: intentionally minimal wrapper around reused source, not an independent implementation.

## `sources/bpf-next/arch/x86/boot/compressed/early_serial_console.c`
- Purpose: reuses early serial console logic inside the compressed boot stage while placing the serial base variable in `.data`.
- Important symbols/configuration: `early_serial_base __section(".data")`; inclusion of `../early_serial_console.c`.
- Dependencies/integration: used by `misc.c` console/debug output; `.data` placement avoids pre-BSS-zeroing hazards.
- Integration role: ensures serial early-printing works before normal kernel initialization and before `.bss` is safe.
- Risks: direct inclusion means behavior is inherited from another file not shown here; only visible local change is storage placement.
- Study notes: storage-class tweak is important because compressed boot accesses this very early.

## `sources/bpf-next/arch/x86/boot/compressed/efi.c`
- Purpose: early EFI helpers for the compressed boot environment: detect EFI type, locate the system table and config table, and search vendor tables by GUID.
- Important symbols/configuration: `efi_get_type()`, `efi_get_system_table()`, `efi_get_conf_table()`, `efi_find_vendor_table()`, `get_kexec_setup_data()`.
- Dependencies/integration: uses `struct boot_params`, `efi_info`, `efi_setup_data`, `setup_data`, GUID helpers from `efi.h`; called by compressed ACPI and unaccepted-memory code.
- Integration role: provides the decompressor’s EFI namespace and accessors without including full kernel EFI headers.
- Risks: pointer trust is high; kexec setup-data walking assumes well-formed linked list; x86_32 explicitly degrades to non-EFI if critical tables are above 4GB.
- Study notes: kexec may override config table location through `SETUP_EFI`; callers often treat EFI errors as soft fallback conditions, not fatal boot failures.

## `sources/bpf-next/arch/x86/boot/compressed/efi.h`
- Purpose: compressed-boot-local EFI type definitions and GUID constants, isolated from kernel proper EFI namespaces.
- Important symbols/configuration: `efi_guid_t`, `EFI_GUID()`, `ACPI_TABLE_GUID`, `ACPI_20_TABLE_GUID`, `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID`, `efi_*_table_*` structs, `efi_unaccepted_memory`, `efi_soft_reserve_enabled()`.
- Dependencies/integration: consumed by compressed ACPI, EFI, and unaccepted-memory code; explicitly errors if kernel proper EFI headers leaked in.
- Integration role: defines the ABI layout for early raw parsing of EFI system/config tables in the decompressor.
- Risks: structure layout must exactly match firmware ABI; mixed 32/64-bit handling is manual.
- Study notes: `efi_guidcmp()` delegates to `memcmp`; the `efi_soft_reserve_enabled()` API is stubbed out unless `CONFIG_EFI`.

## `sources/bpf-next/arch/x86/boot/compressed/error.c`
- Purpose: central warning/error/panic reporting for the decompressor.
- Important symbols/configuration: `warn()`, `error()`, EFI-stub-only `panic()`.
- Dependencies/integration: relies on `error_putstr()`/`vsnprintf()` from the compressed boot environment and EFI libstub when enabled.
- Integration role: all fatal decompressor failures funnel here; `error()` halts forever with `hlt`.
- Risks: hard-stop behavior means any caller using `error()` is non-recoverable; `panic()` buffer is fixed 1024 bytes.
- Study notes: `warn()` only prints, while `error()` adds `" -- System halted"` and never returns.

## `sources/bpf-next/arch/x86/boot/compressed/error.h`
- Purpose: declarations and attributes for compressed boot warning/fatal routines.
- Important symbols/configuration: prototypes for `warn`, `error`, `panic`; `__noreturn`, `__cold`.
- Dependencies/integration: included across compressed boot sources needing fatal handling.
- Integration role: small interface layer keeping error semantics consistent.
- Risks: header assumes `panic()` exists even though implementation is conditional on `CONFIG_EFI_STUB`; users need matching config context.
- Study notes: `error()` takes `char *`, not `const char *`, unlike `warn()`.

## `sources/bpf-next/arch/x86/boot/compressed/head_32.S`
- Purpose: 32-bit compressed-kernel entry, relocation, BSS clearing, and transfer to `extract_kernel`.
- Important symbols/configuration: `startup_32`, `.Lrelocated`, local GDT, `boot_stack`; uses `LOAD_PHYSICAL_ADDR`, `BP_kernel_alignment`, `BP_init_size`.
- Dependencies/integration: entered from bootloader/setup, calls `extract_kernel`, relies on linked symbols `_bss`, `_ebss`, `_end`, `gdt`, and bootparam offsets.
- Integration role: establishes protected-mode runtime for the 32-bit decompressor, copies the compressed image to a safe place for in-place decompression, and jumps into C.
- Risks: relocation math and copy size assumptions are delicate; startup code is overwritten by page-directory area per comments; incorrect alignment or size handling would self-corrupt the decompressor.
- Study notes: code uses GOT-relative addressing because the compressed kernel is linked as PIE; after relocating itself it repoints the GDTR to the new copy before continuing.

## `sources/bpf-next/arch/x86/boot/compressed/head_64.S`
- Purpose: 64-bit compressed-kernel bootstrap from 32-bit and 64-bit entry paths, including long-mode transition, early page-table setup, relocation, IDT/GDT setup, 5-level paging reconfiguration, and entry into `extract_kernel`.
- Important symbols/configuration: `startup_32`, `startup_64`, `.Lrelocated`, `gdt64`, `boot_idt`, `pgtable`, `top_pgtable`; conditional SEV setup via `startup32_load_idt`, `get_sev_encryption_bit`, `sev_enable`.
- Dependencies/integration: calls `verify_cpu`, `load_stage1_idt`, `configure_5level_paging`, `load_stage2_idt`, `initialize_identity_maps`, `extract_kernel`; includes `../../kernel/verify_cpu.S`.
- Integration role: it is the main x86_64 decompressor launcher and the bridge between bootloader-provided environment and the C decompressor/runtime exception handlers.
- Risks: many mode transitions and page-table mutations under early-boot constraints; comments explicitly note ABI-fixed entry offsets; direct bootloader entry must already have identity mappings for critical regions.
- Study notes: `rva(X)` avoids generating unwanted runtime relocations in `.head.text`; `%r15` preserves `boot_params` across C calls once in 64-bit mode.

## `sources/bpf-next/arch/x86/boot/compressed/ident_map_64.c`
- Purpose: builds and mutates temporary identity-mapped page tables used by the 64-bit decompressor, including page-fault-driven population and SEV/SNP encryption-state adjustments.
- Important symbols/configuration: `kernel_add_identity_map()`, `initialize_identity_maps()`, `set_page_decrypted()`, `set_page_encrypted()`, `set_page_non_present()`, `do_boot_page_fault()`, `do_boot_nmi_trap()`; globals `mapping_info`, `pgt_data`, `top_level_pgt`, `physical_mask`.
- Dependencies/integration: includes `../../mm/ident_map.c`, uses page-table types/macros, CR3 helpers, `boot_params_ptr`, command-line pointer mapping, SEV/SNP hooks, and early IDT fault handlers.
- Integration role: supplies the minimal MMU management that lets the decompressor safely touch boot params, command line, setup_data, and newly faulted pages before the final kernel takes over.
- Risks: page-table allocation space is finite (`BOOT_PGT_SIZE` with warning threshold); changing encryption attributes requires cache/TLB sequencing and SNP RMP state changes; fault handler only tolerates a narrow class of #PFs.
- Study notes: if startup already used `_pgtable`, this code appends to it instead of replacing it; page faults on GHCB pages are treated as fatal.

## `sources/bpf-next/arch/x86/boot/compressed/idt_64.c`
- Purpose: constructs and loads early 64-bit IDT entries for the decompressor, with two setup stages.
- Important symbols/configuration: `set_idt_entry()`, `load_stage1_idt()`, `load_stage2_idt()`, `cleanup_exception_handling()`.
- Dependencies/integration: uses `boot_idt`/`boot_idt_desc` from `head_64.S`, handler entrypoints from `idt_handlers_64.S`, and SEV status/handlers when enabled.
- Integration role: stage 1 installs the minimum handler set needed before full identity-map setup; stage 2 adds #PF and NMI handling and the later #VC path used after GHCB/page-table setup.
- Risks: incorrect gating of #VC handlers can break encrypted guests; `cleanup_exception_handling()` zeros the IDT, so anything after that cannot rely on decompressor exception support.
- Study notes: stage 2 always installs `boot_page_fault` and `boot_nmi_trap`, and conditionally installs `boot_stage2_vc` only when guest type detection says it is needed.

## `sources/bpf-next/arch/x86/boot/compressed/idt_handlers_64.S`
- Purpose: assembly entry stubs for early decompressor exceptions.
- Important symbols/configuration: `EXCEPTION_HANDLER` macro; handlers `boot_page_fault`, `boot_nmi_trap`, `boot_stage1_vc`, `boot_stage2_vc`.
- Dependencies/integration: builds a `pt_regs`-like stack frame and calls C handlers defined elsewhere; uses `ORIG_RAX` offset from `../../entry/calling.h`.
- Integration role: bridges raw interrupt/trap entry to C-level early fault handling before the normal kernel IDT/entry machinery exists.
- Risks: stack layout must match the C handlers’ expectations; error-code vs non-error-code vectors are differentiated manually in macro use.
- Study notes: all handlers return via `iretq`; for vectors without CPU-pushed error code, the macro synthesizes one by pushing `0`.

## `sources/bpf-next/arch/x86/boot/compressed/kaslr.c`
- Purpose: compressed-boot KASLR implementation for choosing randomized physical and virtual kernel placement, including entropy gathering and free-memory slot discovery.
- Important symbols/configuration: `get_boot_seed()`, `choose_random_location()`, `mem_avoid[]`, `immovable_mem`, `mem_limit`, `process_efi_entries()`, `process_e820_entries()`, `process_kho_entries()`, `find_random_phys_addr()`, `find_random_virt_addr()`.
- Dependencies/integration: includes generic `../../lib/kaslr.c`, uses command-line parsing, ACPI immovable-memory enumeration, EFI memory map parsing, setup_data walking, and boot params/initrd/cmdline metadata from `misc.c`.
- Integration role: decides where the decompressor should place the decompressed kernel and sets `KASLR_FLAG` in boot params.
- Risks: only supports up to four `memmap=` avoid regions; slot accounting is capped at `MAX_SLOT_AREA`; several firmware/EFI assumptions can disable KASLR rather than fail boot; memory-hotremove handling depends on SRAT parsing.
- Study notes: avoided regions include the entire decompressor working range, initrd, command line, boot params, setup_data, and optional memmap-reserved regions; on x86_64 virtual randomization is separate from physical.

## `sources/bpf-next/arch/x86/boot/compressed/kernel_info.S`
- Purpose: emits a small read-only `kernel_info` blob for boot-time metadata.
- Important symbols/configuration: `kernel_info`, `"LToP"` header, variable/total size fields, `SETUP_TYPE_MAX`.
- Dependencies/integration: includes `asm/bootparam.h`.
- Integration role: packages a compact structured metadata record into `.rodata.kernel_info`; visible content here is only the maximum allowed setup-data type and empty variable-length payload.
- Risks: consumers depend on fixed binary layout; currently no self-description beyond magic and sizes.
- Study notes: `kernel_info_var_len_data` is empty in this snapshot, so the blob mostly acts as a header/container.

## `sources/bpf-next/arch/x86/boot/compressed/mem.c`
- Purpose: early support for accepting unaccepted memory on confidential-computing guests.
- Important symbols/configuration: `early_is_tdx_guest()`, `arch_accept_memory()`, `init_unaccepted_memory()`.
- Dependencies/integration: uses TDX/SEV headers and helpers, EFI config-table lookup via `efi.c`, and `LINUX_EFI_UNACCEPTED_MEM_TABLE_GUID` from `efi.h`; `misc.c` calls `init_unaccepted_memory()` and `accept_memory()`.
- Integration role: lets the decompressor prepare memory that firmware/hypervisor marked as unaccepted before decompressing into it.
- Risks: unknown platform when unaccepted memory exists is fatal; early TDX detection uses raw CPUID signature matching before later broader guest init.
- Study notes: `init_unaccepted_memory()` reinitializes `unaccepted_table` even if EFI stub may have done so already, covering relocation/copy cases.

## `sources/bpf-next/arch/x86/boot/compressed/mem_encrypt.S`
- Purpose: AMD SEV/SEV-ES early boot assembly support, including discovering the encryption C-bit, handling #VC for CPUID before GHCB setup, loading an early 32-bit IDT, and validating C-bit correctness.
- Important symbols/configuration: `get_sev_encryption_bit`, `sev_es_req_cpuid`, `startup32_vc_handler`, `startup32_load_idt`, `startup32_check_sev_cbit`, globals `sme_me_mask`, `sev_status`, `sev_check_data`.
- Dependencies/integration: uses CPUID, MSRs, `vmmcall`, early 32-bit IDT state, `X86_TRAP_VC`, and includes `../../kernel/sev_verify_cbit.S` for 64-bit side logic.
- Integration role: enables the compressed boot path to survive encrypted-guest startup before full SEV runtime services are available.
- Risks: hypervisor interaction is extremely delicate; malformed or malicious CPUID responses trigger guest termination/halt; paging/C-bit verification intentionally halts on mismatch.
- Study notes: the early #VC handler only supports CPUID exits and advances RIP by 2 bytes to skip the emulated instruction.

## `sources/bpf-next/arch/x86/boot/compressed/misc.c`
- Purpose: central decompressor runtime: console output, allocator setup, kernel decompression, ELF segment extraction, relocation processing, early KASLR/ACPI/EFI/confidential-computing setup, and final handoff to the decompressed kernel entry.
- Important symbols/configuration: `boot_params_ptr`, `free_mem_ptr`, `__putstr/__puthex/__putdec`, `handle_relocations()`, `parse_elf()`, `decompress_kernel()`, `parse_mem_encrypt()`, `extract_kernel()`, exported size constants `kernel_text_size`, `kernel_total_size`, etc.
- Dependencies/integration: includes decompressor backends based on `CONFIG_KERNEL_*`; uses `voffset.h`, `error.c`, `cmdline.c`, ACPI/EFI helpers, `choose_random_location()`, `init_unaccepted_memory()`, `accept_memory()`, `cleanup_exception_handling()`, and bootparam sanitization.
- Integration role: this is the main C entrypoint called from `head_32.S`/`head_64.S`; it decides output placement, initializes debug I/O, finds RSDP, accepts memory if needed, decompresses and relocates the payload, then returns the final kernel entry address.
- Risks: static pointers in this file are dangerous by design because the code is PIC-relocated without normal relocation processing; relocation walker trusts appended relocation tables; ELF parsing only handles `PT_LOAD`; many fatal checks hard-stop boot.
- Study notes: debug output uses both serial and VGA text memory unless SEV-ES disables screen output; `extract_kernel()` clears transient `KASLR_FLAG` before sanitizing boot params, then sets it again only if KASLR is chosen.
