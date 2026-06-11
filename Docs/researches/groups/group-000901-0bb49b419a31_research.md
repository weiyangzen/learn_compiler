## `sources/bpf-next/arch/x86/boot/compressed/misc.h`
Defines the pre-decompression x86 boot environment: it force-disables paravirt/KASAN/FORTIFY-style features, treats `__pa/__va` as identity mappings, and centralizes declarations for allocator, debug I/O, command-line parsing, KASLR, page tables, IDT, EFI, ACPI, SEV/SNP, TDX, and unaccepted-memory helpers. Its many `CONFIG_*`-gated stubs show that compressed-boot code is compiled against a narrowly controlled ABI with minimal indirection; the main study point is how this header constrains what early boot code is allowed to call and how missing features degrade to no-ops.

## `sources/bpf-next/arch/x86/boot/compressed/mkpiggy.c`
Host-side build helper that reads the compressed kernel blob, extracts the final 4-byte little-endian uncompressed size trailer via `get_unaligned_le32()`, and prints assembly defining `input_data`, `z_input_len`, and `z_output_len`. It depends only on libc plus `tools/le_byteshift.h`, and its output feeds the compressed boot image linker path; risk is simple but important: it assumes the blob format ends with that 32-bit size and does almost no format validation beyond file I/O.

## `sources/bpf-next/arch/x86/boot/compressed/pgtable_64.c`
Implements early 5-level paging transition logic for the decompressor, including low-memory trampoline placement (`find_trampoline_placement()`), runtime detection of `LA57`, and `configure_5level_paging()` to switch between 4-level and 5-level paging. It depends on sanitized boot params, EFI signature checks, e820 RAM enumeration, and trampoline code/data from startup objects; key risk is that it edits CR3/CR4 and copies code into reclaimed low memory, so placement correctness, 32-bit addressability, and preserving overwritten trampoline bytes are all critical.

## `sources/bpf-next/arch/x86/boot/compressed/sbat.S`
Tiny assembly source that emits the `.sbat` section by `incbin`-ing `CONFIG_EFI_SBAT_FILE`. Its integration role is purely binary metadata for EFI Secure Boot revocation flows, and the main study note is that the content is build-configured rather than generated in code.

## `sources/bpf-next/arch/x86/boot/compressed/sev-handle-vc.c`
Provides the stage-2 SEV-ES/SNP `#VC` handler used before full kernel facilities exist, embedding minimal instruction-decoder support by directly including `inat.c`, `insn.c`, and shared SEV VC emulation code. Key symbols are `vc_decode_insn()`, `insn_has_rep_prefix()`, and `do_boot_stage2_vc()`, which only handles `RDTSC/RDTSCP`, `IOIO`, and `CPUID`; the risk is intentionally narrow coverage, where unsupported exits or setup failures terminate the guest immediately.

## `sources/bpf-next/arch/x86/boot/compressed/sev.c`
Compressed-boot SEV/SNP bring-up code: it manages the temporary GHCB page, SNP page-state transitions, CC blob discovery, SEV capability checks, GHCB protocol negotiation, SNP feature validation, and identity-map preparation for CPUID/CC blob access. It includes shared startup logic from `sev-shared.c`, uses EFI/setup-data lookup paths, and writes MSRs/uses `VMGEXIT`; study focus should be the sequencing in `sev_enable()` and the split between early detection, GHCB setup, SNP verification, and later shutdown of decrypted GHCB mappings.

## `sources/bpf-next/arch/x86/boot/compressed/sev.h`
Small compressed-boot SEV header exposing `snp_accept_memory()`, `sev_get_status()`, `early_is_sevsnp_guest()`, and inline GHCB MSR accessors when `CONFIG_AMD_MEM_ENCRYPT` is enabled, otherwise stubbing them out. Its role is to isolate compressed code from broader SEV internals; the main note is that GHCB MSR access is treated as a primitive ABI even this early.

## `sources/bpf-next/arch/x86/boot/compressed/string.c`
Supplies decompressor-safe memory primitives by including common boot string code and overriding `memcpy/memmove/memset` with simple implementations that avoid surprising compiler/runtime behavior in the minimal environment. The standout symbol is overlap-detecting `memcpy()` that warns and falls back to `memmove()`, and the risk/study note is that correctness is prioritized over full libc semantics or peak performance.

## `sources/bpf-next/arch/x86/boot/compressed/tdcall.S`
Assembly wrapper that simply includes shared TDX hypercall assembly from `../../coco/tdx/tdcall.S`. Its integration role is to make the TDX call path available inside the compressed boot build without duplicating logic.

## `sources/bpf-next/arch/x86/boot/compressed/tdx-shared.c`
Thin translation unit that includes shared TDX logic with `error.h` in scope. It exists to compile the common TDX support into the compressed boot image; study emphasis is on inclusion-based code sharing across boot stages.

## `sources/bpf-next/arch/x86/boot/compressed/tdx.c`
Early TDX guest detection and I/O redirection: `early_tdx_detect()` checks the TDX CPUID signature and, if present, swaps `pio_ops` over to TDX hypercall-backed `inb/outb/outw` helpers. It depends on `cpuid_count()`, shared TDX ABI structs, and the indirection layer in `io.h`; the key risk is that once detected, even basic port I/O semantics depend on successful `TDVMCALL`.

## `sources/bpf-next/arch/x86/boot/compressed/tdx.h`
Header exposing `early_tdx_detect()` only when `CONFIG_INTEL_TDX_GUEST` is enabled, else a stub. It is a minimal feature gate for compressed boot code.

## `sources/bpf-next/arch/x86/boot/compressed/vmlinux.lds.S`
Linker script for the compressed kernel image, laying out `.head.text`, compressed payload, text/rodata/data/bss, optional `.sbat`, and optional `.pgtable`, while defining `_head/_end/_pgtable` and related section symbols. Its assertions against `.got`, `.plt`, and runtime relocation sections are especially important: this binary must not depend on dynamic indirection/relocation at runtime, which matches the constraints documented in `misc.h`.

## `sources/bpf-next/arch/x86/boot/copy.S`
16-bit real-mode assembly implementations of `memcpy`, `memset`, `copy_from_fs`, and `copy_to_fs` using `rep movs/stos` and temporary segment register switching. These are foundational helpers for setup-mode code that reads BIOS memory and video memory; the main study point is their calling convention and reliance on 16-bit segmented execution.

## `sources/bpf-next/arch/x86/boot/cpu.c`
User-facing wrapper around CPU validation: `validate_cpu()` calls lower-level checks, formats CPU family names via `cpu_name()`, and prints missing feature strings with `show_cap_strs()`. It depends on generated capability strings and lower-level detection in `cpucheck.c`; its integration role is to convert silent feature failures into boot-time diagnostics.

## `sources/bpf-next/arch/x86/boot/cpucheck.c`
Core early CPU capability checker that is careful to be buildable in 16/32/64-bit contexts, compares `cpu.flags` against `REQUIRED_MASK*`, and includes vendor/model-specific workarounds for AMD SSE, VIA CX8, Transmeta masked bits, Intel `forcepae`, and the KNL erratum. It depends on `cpuflags.c`, MSR access, command-line parsing, and generated required masks; risk is high because this file is policy-heavy and can change bootability based on subtle vendor quirks.

## `sources/bpf-next/arch/x86/boot/cpuflags.c`
Collects early CPU feature bits into global `cpu`/`cpu_vendor`, using `has_fpu()`, `has_eflag()`, and raw `cpuid`/`cpuid_count()` to populate selected `NCAPINTS` words. It is the low-level data supplier for `cpucheck.c`; study notes are the one-time `loaded_flags` caching and the intentionally partial population of feature words relevant to early boot decisions.

## `sources/bpf-next/arch/x86/boot/cpuflags.h`
Declares the compact early-boot CPU feature model (`struct cpu_features`), globals, and helpers like `get_cpuflags()`/`cpuid_count()`, with `has_eflag()` stubbed true on 64-bit builds. Its role is to define the ABI between boot CPU probing and validation logic.

## `sources/bpf-next/arch/x86/boot/ctype.h`
Minimal boot-local character helpers: only `isdigit()` and `isxdigit()`. It exists so early code avoids pulling in fuller libc/kernel ctype machinery.

## `sources/bpf-next/arch/x86/boot/early_serial_console.c`
Parses `earlyprintk=` and `console=uart8250,io,...` boot arguments, initializes a UART8250-compatible serial port, and exports `console_init()` plus `early_serial_base`. It depends on `cmdline_find_option*()`, `simple_strtoull()`, and low-level `inb/outb`; the risk is mostly parsing ambiguity and hardware assumptions, but it is central for obtaining diagnostics before the full console stack exists.

## `sources/bpf-next/arch/x86/boot/edd.c`
Queries BIOS Enhanced Disk Drive data and optional MBR signatures for boot disks, storing results into `boot_params.eddbuf` and `boot_params.edd_mbr_sig_buffer`, controlled by `edd=` cmdline options. It depends on BIOS `int 0x13`, boot heap availability, and `linux/edd.h`; key study point is how it carefully bounds heap use while tolerating buggy BIOSes.

## `sources/bpf-next/arch/x86/boot/genimage.sh`
Build script for producing bootable floppy, hard disk, and ISO images around a `bzImage`, initrds, Syslinux/Isolinux, optional EFI shell, and mtools/genisoimage utilities. Important helpers are `efiarch()`, `findsyslinux()`, `findovmf()`, and the per-format generators; risk/study notes are that it does format sniffing by raw PE header parsing and makes several host-environment assumptions about installed tools and filesystem layout.

## `sources/bpf-next/arch/x86/boot/header.S`
Defines the x86 boot protocol header, optional PE/COFF EFI stub headers, decompression safety size calculations, setup entry path, and initial real-mode stack/BSS initialization before calling `main`. This is one of the most ABI-sensitive files in the subset: fields like `hdr`, `xloadflags`, `payload_offset`, `init_size`, and EFI handover offsets are consumed by loaders and later boot stages, while the extraction offset math embeds policy about worst-case decompressor expansion.

## `sources/bpf-next/arch/x86/boot/install.sh`
Very small install helper that rotates existing `vmlinuz`/`System.map`, copies in the new image, and invokes `lilo` if present. Its role is legacy deployment glue, with obvious risk from unquoted paths and distribution-specific assumptions.

## `sources/bpf-next/arch/x86/boot/io.h`
Introduces the `port_io_ops` indirection layer for `inb/outb/outw`, defaulting to native port I/O but allowing TDX to override them with hypercall-backed implementations. This header is an important integration seam because it lets common early boot code stay oblivious to whether port I/O is real hardware I/O or mediated by the confidential-computing environment.

## `sources/bpf-next/arch/x86/boot/main.c`
Top-level real-mode setup entry: it initializes default I/O ops, copies header data into `boot_params`, starts the early console, sets up heap bounds, validates the CPU, probes memory/APM/EDD/video, and finally transitions to protected mode. It is the orchestration hub for the 16-bit boot path, and the key study note is the strict sequencing of console/heap/CPU/memory/video before `go_to_protected_mode()`.

## `sources/bpf-next/arch/x86/boot/memory.c`
Performs BIOS memory detection via `E820`, `E801`, and `0x88`, filling `boot_params.e820_table`, `alt_mem_k`, and `screen_info.ext_mem_k`. The code is defensive about BIOS oddities, especially in `detect_memory_e820()`, where a temporary buffer is used because some BIOSes mutate only parts of the returned structure.

## `sources/bpf-next/arch/x86/boot/mkcpustr.c`
Host tool that compresses CPU feature string tables into a compact byte/string format used by setup code, emitting conditional entries only for required feature bits. It includes kernel feature headers and `capflags.c` directly; its integration role is build-time generation of the data consumed by `show_cap_strs()`.

## `sources/bpf-next/arch/x86/boot/mtools.conf.in`
Template mtools config describing logical drives for real floppy, floppy images, and hard-disk images rooted at `@OBJ@`. It is purely build tooling, but it codifies assumptions used by `genimage.sh` and related boot-image targets.

## `sources/bpf-next/arch/x86/boot/pm.c`
Prepares the machine for the real-mode to protected-mode transition: optional `realmode_swtch` callback, A20 enable, PIC masking, coprocessor reset, null IDT, aligned GDT, and final jump via `protected_mode_jump()`. It depends on `boot_params.hdr`, low-level I/O, and descriptor macros; study focus is the hardware quiescing sequence and legacy BIOS/NMI handling before flipping modes.

## `sources/bpf-next/arch/x86/boot/pmjump.S`
Contains the actual mode-switch assembly: set PE in `CR0`, far jump into 32-bit code, reload flat segments, load TR/LDTR, clear general-purpose registers mandated by the boot protocol, and jump to the 32-bit kernel entrypoint with `%esi` holding `boot_params`. It is tiny but ABI-critical, and risks are entirely in register/segment/state correctness.

## `sources/bpf-next/arch/x86/boot/printf.c`
Space-conscious early `printf` implementation with `vsprintf`, integer formatting, width/precision/flags support, and no 64-bit format handling. It depends on local string helpers and `puts()`, and its study value is mostly in understanding which formatting features setup code can rely on.

## `sources/bpf-next/arch/x86/boot/regs.c`
Helper to initialize a `biosregs` structure for BIOS interrupts by zeroing it, presetting `CF`, and copying current segment registers. Its role is small but pervasive because nearly every BIOS call path in this subset starts with `initregs()`.

## `sources/bpf-next/arch/x86/boot/startup/Makefile`
Build rules for position-independent x86 startup objects, explicitly disabling exports, ftrace/LTO/sanitizers/stack protector, enabling per-object `objtool --noabs`, and prefixing startup object symbols with `__pi_` via `objcopy`. The big integration idea is confinement: startup code must only call other startup code unless a symbol is deliberately re-exported.

## `sources/bpf-next/arch/x86/boot/startup/efi-mixed.S`
Implements mixed-mode EFI support, including 32-bit entrypoints, switching from 32-bit firmware execution into 64-bit kernel stub mode, and a thunk (`__efi64_thunk`) for temporarily re-entering 32-bit EFI services from 64-bit code. It manipulates GDT/CR0/CR3/EFER directly and builds temporary page tables in `.bss`; the main risk is architectural complexity around mode switches and ABI translation between x86-64 SysV and i386 call conventions.

## `sources/bpf-next/arch/x86/boot/startup/exports.h`
Linker-style export aliases mapping selected startup symbols from `__pi_*` names to public names like `early_set_pages_state`, `sev_es_terminate`, and `snp_cpuid`. Its purpose is to selectively pierce the startup-code namespace confinement established in the Makefile.

## `sources/bpf-next/arch/x86/boot/startup/gdt_idt.c`
Sets up bringup GDT/IDT structures for early 64-bit startup before the regular kernel IDT machinery is usable, with optional SEV VC handler installation in `startup_64_load_idt()`. It depends on descriptor helpers and SEV symbols, and its integration role is to provide a minimal exception environment during the earliest 64-bit execution window.

## `sources/bpf-next/arch/x86/boot/startup/la57toggle.S`
Template 32-bit trampoline used by compressed boot code to toggle `CR4.LA57` while preserving 64-bit callee-save registers and reconstructing a 64-bit stack across the temporary mode switch. Important symbols are `trampoline_32bit_src` and `trampoline_ljmp_imm_offset`; the hard size cap enforced by `.org` is a key study note because `pgtable_64.c` assumes a fixed maximum code footprint.

## `sources/bpf-next/arch/x86/boot/startup/map_kernel.c`
Builds and fixes up early top-level page tables for the 64-bit kernel transition, handling 4-level vs 5-level paging, identity maps for switchover, SME encryption mask adjustments, and invalidation of speculative mappings outside the loaded kernel image. It depends on prebuilt page-table arrays, SEV/SME helpers, and load-time relocation math; this file is central to how the boot loader’s physical placement becomes the kernel’s initial virtual mapping.

## `sources/bpf-next/arch/x86/boot/startup/sev-shared.c`
Large shared SEV/SNP support body included into both compressed boot and startup/runtime code, covering guest termination, GHCB hypervisor feature discovery, SVSM call plumbing, CPUID-table copying and postprocessing, early `#VC` handling without a GHCB page, CC blob lookup from `setup_data`, and page-state transition helpers. It is a major integration layer across boot stages, and the main study note is that inclusion-based sharing plus `__BOOT_COMPRESSED` conditionals let one codebase serve both the decompressor and the startup kernel with slightly different helper bindings.

## `sources/bpf-next/arch/x86/boot/startup/sev-startup.c`
Kernel-startup-side SEV/SNP glue that reuses `sev-shared.c` and provides exported runtime-callable helpers like `early_set_pages_state()`, `early_snp_set_memory_private/shared()`, `snp_init()`, and SVSM setup/remap logic. Its integration role is to continue confidential-computing setup after the decompressor hands off, especially for direct firmware boots and for wiring the boot-time CC blob/SVSM calling area into the running kernel’s early environment.

## `sources/bpf-next/arch/x86/boot/startup/sme.c`
Implements SME/SEV/SNP memory-encryption enablement and in-place kernel/initrd encryption, including workarea/page-table construction, encrypted/decrypted dual mappings, page-size-aware mapping population, and final `sme_enable()` capability probing. This is one of the most delicate files in the set because it combines CPUID/MSR policy, CC blob/SNP consistency checks, physical-mask changes, and self-relocating encryption mechanics in an identity-mapped early-boot environment.

## `sources/bpf-next/arch/x86/boot/string.c`
Common boot string/number parsing implementation: `memcmp/bcmp`, `strcmp/strncmp`, length/search helpers, legacy `simple_strto*`, and checked `kstrtoull`/`boot_kstrtoul`. It is shared by real-mode setup code and supports cmdline/config parsing; study notes are the intentionally small API surface and custom 64-bit division/parsing logic to avoid pulling in heavier runtime support.

## `sources/bpf-next/arch/x86/boot/string.h`
Declares boot string/memory helpers and then redefines `memcpy/memset/memcmp` to builtin versions by default, with local implementations still available by name. This is a subtle integration point: some boot code wants compiler builtins for simplicity, while compressed boot overrides selected routines with environment-safe implementations.

## `sources/bpf-next/arch/x86/boot/tty.c`
Implements primitive screen and serial output plus keyboard input/timeouts using BIOS interrupts and optional early serial I/O. `putchar()`, `puts()`, `getchar()`, `kbd_flush()`, and `getchar_timeout()` are the user interaction core for setup/video menus; risk is legacy BIOS dependence and very simple timeout logic based on CMOS seconds.

## `sources/bpf-next/arch/x86/boot/version.c`
Defines `kernel_version[]` from generated build metadata. Its role is straightforward boot-time/version-string exposure.

## `sources/bpf-next/arch/x86/boot/vesa.h`
Packed structure definitions for VESA BIOS general and mode information tables plus `VESA_MAGIC`. It is a pure ABI description header used by video probing/mode-setting code; correctness depends on exact packing and field layout.

## `sources/bpf-next/arch/x86/boot/video-bios.c`
Probes conventional BIOS text modes by actually switching candidate modes, verifying they look like text mode via VGA register checks, and registering them in the mode table. It integrates as an “unsafe” video card backend, and the study point is that mode discovery is empirical and can transiently perturb the display state.

## `sources/bpf-next/arch/x86/boot/video-mode.c`
Contains generic video-mode selection logic across all registered card backends: probing cards, testing if a mode is defined, matching menu IDs or resolutions to `mode_info`, optionally recalculating VGA vertical timings, and storing the selected canonical mode in `boot_params`. It is the dispatcher layer between the UI in `video.c` and per-backend setters.

## `sources/bpf-next/arch/x86/boot/video-vesa.c`
VESA backend that probes available VBE modes, classifies them as text or graphics, sets selected modes via BIOS calls, and for graphics mode stores framebuffer/EDID/PM info back into `boot_params.screen_info`. It depends heavily on exact VBE ABI structures and `CONFIG_BOOT_VESA_SUPPORT`/`CONFIG_FIRMWARE_EDID`; risk is BIOS variability and the split between text and LFB graphics initialization paths.

## `sources/bpf-next/arch/x86/boot/video-vga.c`
Provides built-in VGA/EGA/CGA mode tables plus low-level routines to switch fonts, scanlines, and vertical timings for classic text modes like `80x43`, `80x50`, and `80x60`. It also performs the primary adapter probe and seeds baseline mode lists; study focus should be direct register programming and the assumption that this backend runs first.

## `sources/bpf-next/arch/x86/boot/video.c`
Top-level video selection UI and state preservation layer: it stores current mode/cursor data, optionally displays a mode menu, probes safe and unsafe card backends, switches modes, stores EDID/mode params, and restores saved text screens when possible. It integrates most of the video subsystem and is one of the few interactive parts of setup, with risks around heap use for saved screens and BIOS-driven mode transitions.

## `sources/bpf-next/arch/x86/boot/video.h`
Declares the boot video subsystem ABI: mode-number namespaces, `mode_info`/`card_info`, global adapter/render-state flags, indexed VGA register helpers, and the linker-collected `video_cards` section. It is the contract tying together the various backend files and the generic mode-selection logic.

## `sources/bpf-next/arch/x86/coco/Makefile`
Top-level Confidential Computing build rules that always include `core.o` and conditionally include `tdx/` and `sev/` subdirectories based on config. It is small, but it shows the feature split between generic CoCo capability plumbing and vendor-specific implementations.

## `sources/bpf-next/arch/x86/coco/core.c`
Defines generic confidential-computing capability checks and address-bit transforms: `cc_platform_has()`, `cc_mkenc()`, `cc_mkdec()`, vendor/bitmask globals, host SNP flags, and CoCo RNG seeding via `RDRAND`. It depends on AMD `sev_status/sme_me_mask` conventions and Intel TDX semantics, so its key study point is the normalized abstraction layer over very different vendor encryption-bit meanings.

## `sources/bpf-next/arch/x86/coco/sev/Makefile`
Build rules for SEV runtime support objects (`core.o`, `noinstr.o`, `vc-handle.o`, `svsm.o`) with sanitizers/GCOV selectively disabled for `noinstr.o`. Its role is mostly build hygiene for sensitive low-level code that must not be instrumented.
