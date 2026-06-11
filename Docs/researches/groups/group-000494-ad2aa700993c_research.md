## `sources/binutils-gdb/ld/configure.ac`
Purpose: Autoconf entrypoint for `ld`; it discovers host/target, toolchain features, libraries, defaults, and emits `config.h`, `Makefile`, and target/emulation build variables. Important knobs: `--with-sysroot`, `--enable-gold`, `--enable-got`, compressed-debug defaults, ELF hardening defaults (`relro`, `textrel-check`, `separate-code`, `rosegment`, execstack/RWX warnings), hash style, `libctf`, `jansson`, `xxhash`, and per-target emulation enumeration via `configure.tgt`/`config.bfd`. Dependencies/integration: pulls in `../bfd/version.m4`, `development.sh`, `configure.host`, `configure.tgt`, `config.bfd`, gettext, zlib/zstd, optional jansson/xxhash; it computes `EMUL`, `EMULATION_OFILES`, `EMULATION_LIBPATH`, test library paths, and many `DEFAULT_*` macros consumed by ld sources and generated emulation code. Risks/study: much linker behavior is compile-time defaulted here, so distro behavior differences often trace back to this file; target loop logic, `source_sh` of `emulparams/*.sh`, and `AC_DEFINE_UNQUOTED` defaults are the main control points.

## `sources/binutils-gdb/ld/deffile.h`
Purpose: Public data model and API for `.DEF` parsing, covering PE/Windows-style exports, imports, sections, stack/heap, versioning, and exclude-symbol directives. Important symbols: `def_file`, `def_file_export`, `def_file_import`, `def_file_module`, `def_file_section`, plus constructors/mutators like `def_file_parse`, `def_file_add_export`, `def_file_add_import[_from|_at]`, and `def_get_module`. Dependencies/integration: depends on BFD types like `bfd_vma` and on a parser/implementation elsewhere; this header defines the ABI expected by PE/DEF handling code. Risks/study: many fields allow sentinel values (`NULL`, `-1`, zero ordinal), so callers must distinguish “unspecified” from actual zero-like values; `name[1]` in `def_file_module` is the classic flexible-array idiom to note.

## `sources/binutils-gdb/ld/dep-in.sed`
Purpose: Sed postprocessor for dependency files, normalizing multiline make dependencies and rewriting source/include paths into make variables. Important transforms: joins backslash-newline continuations, strips `./`, substitutes `@INCDIR@`, `@BFDDIR@`, `@SRCDIR@`, drops host-specific BFD headers and `../intl/libintl.h`, then rewrites spaces into make-style continuation lines. Dependencies/integration: used by build rules generating dependency includes for ld sources. Risks/study: path-based filters are brittle if directory layout changes; the trailing `A`/`B` marker trick is non-obvious and worth reading with the generated make fragment in mind.

## `sources/binutils-gdb/ld/elf-hints-local.h`
Purpose: Local copy of FreeBSD-style ELF hints file layout used to read `ldconfig` hint caches. Important symbols: `struct elfhints_hdr`, `ELFHINTS_MAGIC`, `_PATH_ELF_HINTS`. Dependencies/integration: only includes `<stdint.h>`; consumers can parse `/var/run/ld-elf.so.hints` without relying on system headers. Risks/study: layout is ABI-sensitive; fields are raw file offsets/sizes, so endian/packing expectations matter when used on non-native hosts.

## `sources/binutils-gdb/ld/emulparams/aarch64elf.sh`
Purpose: Base AArch64 bare-metal ELF emulation parameters. Key config: sources `dt-relr.sh`, sets `ARCH=aarch64`, 64-bit little-endian default format, `SCRIPT_NAME=elf`, `EXTRA_EM_FILE=aarch64elf`, shared/PIE script generation, GOT/PLT sizing, embedded defaults, start symbols, `.ARM.attributes`, and simulator `STACK_ADDR`. Dependencies/integration: consumed by `genscripts.sh` and ld emulation templates; imported by big-endian variants. Risks/study: `NO_SMALL_DATA` and fixed `TEXT_START_ADDR`/`STACK_ADDR` reflect embedded assumptions; `HAVE_DT_RELR` option support is injected from the sourced fragment.

## `sources/binutils-gdb/ld/emulparams/aarch64elf32.sh`
Purpose: ILP32 AArch64 bare-metal variant. Key config: `ARCH="aarch64:ilp32"`, `ELFSIZE=32`, 32-bit AArch64 output formats, smaller `SEPARATE_GOTPLT=12`, otherwise inherits the same embedded ELF structure as the 64-bit base. Dependencies/integration: also sources `dt-relr.sh`; reuses `EXTRA_EM_FILE=aarch64elf`. Risks/study: unusual ABI combination; any code assuming AArch64 implies 64-bit ELF would be wrong here.

## `sources/binutils-gdb/ld/emulparams/aarch64elf32b.sh`
Purpose: Big-endian ILP32 wrapper. Key config: sources `aarch64elf32.sh` then overrides `OUTPUT_FORMAT` to `elf32-bigaarch64`. Dependencies/integration: minimal specialization layer. Risks/study: only the primary output format changes here; other endian-sensitive defaults remain inherited.

## `sources/binutils-gdb/ld/emulparams/aarch64elfb.sh`
Purpose: Big-endian LP64 wrapper. Key config: sources `aarch64elf.sh` and overrides `OUTPUT_FORMAT` to `elf64-bigaarch64`. Dependencies/integration: thin endian variant of the base AArch64 ELF emulation. Risks/study: same caveat as other wrappers: only explicit overrides differ.

## `sources/binutils-gdb/ld/emulparams/aarch64fbsd.sh`
Purpose: FreeBSD-flavored AArch64 ELF configuration. Key config: similar to Linux/GNU AArch64 but `TEXT_START_ADDR=0x400000`, direct `PROVIDE (__data_start = .);`, aligned `PLT`, and no embedded stack default. Dependencies/integration: sources `dt-relr.sh`; intended for FreeBSD userland layout. Risks/study: PLT alignment and OS-start-address choices affect ABI-visible binary layout.

## `sources/binutils-gdb/ld/emulparams/aarch64fbsdb.sh`
Purpose: Big-endian FreeBSD AArch64 wrapper. Key config: sources `aarch64fbsd.sh`, overrides `OUTPUT_FORMAT` to `elf64-bigaarch64`. Dependencies/integration: endian specialization only. Risks/study: verify downstream tools actually support this format; the file itself adds no further policy.

## `sources/binutils-gdb/ld/emulparams/aarch64gnu.sh`
Purpose: GNU userland AArch64 configuration. Key config: largely matches the FreeBSD/Linux AArch64 userland profile with 64-bit ELF, shared/PIE scripts, `PLT` alignment, and `__data_start` symbol. Dependencies/integration: uses `EXTRA_EM_FILE=aarch64elf`; unlike Linux flavor, no interpreter or libpath suffix logic is added here. Risks/study: this is the generic GNU-side baseline, so OS-specific behaviors must come from wrappers, not this file.

## `sources/binutils-gdb/ld/emulparams/aarch64haiku.sh`
Purpose: Haiku AArch64 linker parameters. Key config: same general AArch64 ELF userland setup plus `source_sh .../elf_haiku.sh`, which supplies Haiku’s runtime loader path. Dependencies/integration: combines AArch64 defaults with shared Haiku ELF interpreter settings. Risks/study: the final interpreter name is inherited indirectly, so behavior is split across files.

## `sources/binutils-gdb/ld/emulparams/aarch64linux.sh`
Purpose: Linux AArch64 ELF emulation. Key config: base AArch64 ELF plus Linux `LIBPATH_SUFFIX=64` for matching emulations and `ELF_INTERPRETER_NAME="/lib/ld-linux-aarch64.so.1"`. Dependencies/integration: sources `dt-relr.sh`; used for Linux shared/PIE binaries and library search path generation. Risks/study: library search policy depends on both `$target` and `$EMULATION_NAME`, so multilib behavior is configured here, not in generic code.

## `sources/binutils-gdb/ld/emulparams/aarch64linux32.sh`
Purpose: Linux ILP32 AArch64 emulation. Key config: 32-bit ELF on AArch64, `LIBPATH_SUFFIX=ilp32`, interpreter `/lib/ld-linux-aarch64_ilp32.so.1`. Dependencies/integration: userland ILP32 Linux variant with shared/PIE generation. Risks/study: ILP32 on AArch64 is niche; path suffix and interpreter naming are the ABI-defining details.

## `sources/binutils-gdb/ld/emulparams/aarch64linux32b.sh`
Purpose: Big-endian Linux ILP32 wrapper. Key config: sources `aarch64linux32.sh`, sets big-endian output format and BE ILP32 interpreter path. Dependencies/integration: thin big-endian override layer. Risks/study: interpreter path is explicitly BE-specific here, unlike some wrappers that only change format.

## `sources/binutils-gdb/ld/emulparams/aarch64linuxb.sh`
Purpose: Big-endian Linux LP64 wrapper. Key config: sources `aarch64linux.sh`, sets big-endian output and `/lib/ld-linux-aarch64_be.so.1`. Dependencies/integration: endian-specific Linux userland flavor. Risks/study: runtime-loader path is part of the ABI; this file is where BE Linux diverges materially.

## `sources/binutils-gdb/ld/emulparams/aarch64nto.sh`
Purpose: QNX Neutrino AArch64 ELF configuration. Key config: `EXTRA_EM_FILE=nto`, QNX interpreter `/usr/lib/ldqnx-64.so.2`, `_btext`/`__data_start`-style symbols, cache-line-aligned PLT, and conditional GOTPLT sizing. Dependencies/integration: OS-specific emulation using AArch64 ELF script template. Risks/study: `SEPARATE_GOTPLT` is expression-based here, unlike fixed numeric settings elsewhere.

## `sources/binutils-gdb/ld/emulparams/aarch64pe.sh`
Purpose: PE/COFF linker parameters for AArch64 Windows targets. Key config: `SCRIPT_NAME=pep`, `OUTPUT_FORMAT="pei-aarch64-little"`, relocatable format `pe-aarch64-little`, PE subsystem default, underscore initial symbol char, page size, auto-import generation. Dependencies/integration: drives PE template/emulation instead of ELF. Risks/study: this is a format-family switch, not a minor variant; PE semantics come from `TEMPLATE_NAME=pep`.

## `sources/binutils-gdb/ld/emulparams/aix5ppc.sh`
Purpose: AIX linker parameters for PowerPC. Key config: `TEMPLATE_NAME=aix`, `SCRIPT_NAME=aix`, 32/64-bit XCOFF output formats, `ARCH=powerpc`. Dependencies/integration: consumed by AIX emulation templates rather than ELF scripts. Risks/study: dual-format definitions matter for bi-arch handling.

## `sources/binutils-gdb/ld/emulparams/aix5rs6.sh`
Purpose: AIX linker parameters for RS/6000 naming. Key config: same XCOFF/AIX setup as `aix5ppc.sh` but `ARCH=rs6000`. Dependencies/integration: architecture-name distinction likely feeds BFD target matching. Risks/study: format values are identical; only `ARCH` differentiates behavior.

## `sources/binutils-gdb/ld/emulparams/aixppc.sh`
Purpose: Older/non-AIX5 PowerPC AIX/XCOFF settings. Key config: 32-bit format `aixcoff-rs6000`, 64-bit format `aixcoff64-rs6000`, `ARCH=powerpc`. Dependencies/integration: parallel to `aix5ppc.sh` with different 64-bit format name. Risks/study: subtle format-string changes likely map to different BFD backends/ABI revisions.

## `sources/binutils-gdb/ld/emulparams/aixrs6.sh`
Purpose: RS/6000 variant of the non-AIX5 XCOFF configuration. Key config: same as `aixppc.sh` with `ARCH=rs6000`. Dependencies/integration: architecture aliasing for AIX/XCOFF. Risks/study: same note as above: apparent duplication hides backend-selection significance.

## `sources/binutils-gdb/ld/emulparams/alpha.sh`
Purpose: ECOFF Alpha configuration. Key config: `SCRIPT_NAME=alpha`, `OUTPUT_FORMAT="ecoff-littlealpha"`, `ARCH=alpha`. Dependencies/integration: very small parameter set for an older binary format family. Risks/study: no ELF/shared-library logic here; consumers must not assume generic ELF features.

## `sources/binutils-gdb/ld/emulparams/alphavms.sh`
Purpose: VMS Alpha configuration. Key config: `SCRIPT_NAME=alphavms`, `OUTPUT_FORMAT="vms-alpha"`, `ARCH=alpha`, `EXTRA_EM_FILE=vms`. Dependencies/integration: VMS-specific extra emulation code is required. Risks/study: another non-ELF path; behavior likely diverges heavily in emulation code.

## `sources/binutils-gdb/ld/emulparams/arc-endianness.sh`
Purpose: Helper fragment choosing ARC endianness from `$target`. Key config: sets `ARC_ENDIAN` to `big` for `arceb-*`, otherwise `little`. Dependencies/integration: sourced by ARC emulation parameter files before selecting output formats. Risks/study: wildcard default means “all targets” builds fall back to little-endian.

## `sources/binutils-gdb/ld/emulparams/arc-nps.sh`
Purpose: NPS-specific linker-script fragment for ARC, defining fixed overlays and CMEM/fmt-slot symbols. Key config: populates `OTHER_SECTIONS` only when relocating, with many `PROVIDE` symbols and hard-coded overlay/slot VMAs. Dependencies/integration: sourced by ARC NPS variants to extend linker scripts. Risks/study: hard-coded addresses and many generated symbols make ABI/layout very target-specific; only active in relocating links.

## `sources/binutils-gdb/ld/emulparams/arcelf.sh`
Purpose: Embedded ARC ELF baseline. Key config: sources endianness helper, sets output format accordingly, `SCRIPT_NAME=elfarc`, entry `__start`, vector-table offset `TEXT_START_ADDR=0x100`, small-data symbols, JLI table, profile-section discard, `EMBEDDED=yes`, shared-script generation. Dependencies/integration: base ARC ELF template input. Risks/study: output format is runtime-selected by shell logic, so build host shell semantics matter.

## `sources/binutils-gdb/ld/emulparams/arclinux.sh`
Purpose: Linux ARC ELF configuration. Key config: endianness-based output, userland addresses/pagesizes, shared/PIE/combreloc generation, discard profiling sections, `NO_SMALL_DATA=yes`, `SEPARATE_GOTPLT=4`. Dependencies/integration: adds Linux-style shared linking over the ARC baseline. Risks/study: unlike embedded ARC, this removes embedded assumptions and enables RELRO-supporting layout.

## `sources/binutils-gdb/ld/emulparams/arclinux_nps.sh`
Purpose: Linux ARC NPS specialization. Key config: sources `arclinux.sh` then `arc-nps.sh` to append NPS memory overlays/symbols. Dependencies/integration: composition-based specialization rather than standalone settings. Risks/study: the order matters because `arc-nps.sh` prepends/appends `OTHER_SECTIONS`.

## `sources/binutils-gdb/ld/emulparams/arcv2elf.sh`
Purpose: ARCv2 embedded memory-layout configuration with fixed ICCM/DCCM memories. Key config: endianness-based output, memory-region variables (`ICCM_SIZE`, `RAM_*`, `STARTUP_MEMORY`, etc.), `GENERIC_BOARD=no`, JLI/sdata support, embedded ELF baseline. Dependencies/integration: intended for generic script templates that understand named memory regions. Risks/study: memory symbols are part of script generation, not just documentation.

## `sources/binutils-gdb/ld/emulparams/arcv2elfx.sh`
Purpose: ARCv2 embedded generic-board variant. Key config: same format selection as `arcv2elf.sh` but memory region names are abstract (`startup`, `text`, `data`, `sdata`) and `GENERIC_BOARD=yes`. Dependencies/integration: likely pairs with board-provided memory descriptions. Risks/study: behavior differs mainly in script memory-region binding, not format.

## `sources/binutils-gdb/ld/emulparams/arm64pe.sh`
Purpose: Compatibility alias so Clang’s `arm64pe` name maps to GNU ld’s `aarch64pe` setup. Key config: sources `aarch64pe.sh` directly. Dependencies/integration: naming shim only. Risks/study: good example that emulation names can be compatibility surface, not architecture semantics.

## `sources/binutils-gdb/ld/emulparams/arm_wince_pe.sh`
Purpose: Windows CE PE parameters for ARM. Key config: PE script/template, WinCE-specific `OUTPUT_FORMAT`, relocatable format, no underscore prefix, page size, default subsystem. Dependencies/integration: PE backend with ARM/WinCE ABI naming. Risks/study: distinct from generic `armpe.sh`; output-format strings encode WinCE differences.

## `sources/binutils-gdb/ld/emulparams/armelf.sh`
Purpose: Base ARM embedded ELF emulation. Key config: little-endian default, ARM glue/vfp veneer sections, `.ARM.extab/.ARM.exidx` handling, shared/PIE generation, embedded stack address, `NO_SMALL_DATA`, `HAVE_NOINIT`, `HAVE_PERSISTENT`, and `EXTRA_EM_FILE=armelf`. Dependencies/integration: central ARM baseline reused by many OS/endian variants. Risks/study: ARM-specific exception sections and veneer sections are core ABI details; several other files only tweak this base.

## `sources/binutils-gdb/ld/emulparams/armelf_fbsd.sh`
Purpose: FreeBSD ARM variant. Key config: sources `armelf.sh` and `elf_fbsd.sh`, moves `TEXT_START_ADDR` to `0x10000`, sets `TARGET2_TYPE=got-rel`, unsets embedded stack/embedded mode, keeps PIE generation. Dependencies/integration: combines ARM baseline with FreeBSD interpreter path. Risks/study: unsetting `STACK_ADDR`/`EMBEDDED` is a substantive mode switch from bare-metal assumptions.

## `sources/binutils-gdb/ld/emulparams/armelf_fuchsia.sh`
Purpose: Fuchsia ARM variant. Key config: sources `armelf_linux_eabi.sh` then overrides `TEXT_START_ADDR=0x1000`. Dependencies/integration: inherits Linux EABI section layout, but uses Fuchsia load address policy only. Risks/study: minimal override means most behavior is inherited transitively.

## `sources/binutils-gdb/ld/emulparams/armelf_haiku.sh`
Purpose: Haiku ARM configuration. Key config: userland page sizes, `__data_start`, ARM glue sections, ABI-compliant exception sections, `TARGET2_TYPE=got-rel`, `NO_SMALL_DATA`, and Haiku interpreter via `elf_haiku.sh`. Dependencies/integration: standalone userland-style ARM config rather than a tiny wrapper. Risks/study: note the explicit hidden exidx start/end symbol placement differs slightly from other ARM variants.

## `sources/binutils-gdb/ld/emulparams/armelf_linux.sh`
Purpose: Linux ARM baseline. Key config: ARM ELF with shared/PIE generation, `TARGET2_TYPE=got-rel`, Linux userland `TEXT_START_ADDR=0x10000`, data/bss symbols, no small data. Dependencies/integration: base for Linux EABI/FDPIC and big-endian wrappers. Risks/study: lacks explicit exception-table sections; those are added by EABI wrapper.

## `sources/binutils-gdb/ld/emulparams/armelf_linux_eabi.sh`
Purpose: Linux ARM EABI refinement. Key config: sources `armelf_linux.sh` and adds ABI-compliant `.ARM.extab/.ARM.exidx` sections with `__exidx_start/end`. Dependencies/integration: minimal but ABI-critical overlay on Linux ARM. Risks/study: exception table layout is the main distinction between older ARM and EABI modes.

## `sources/binutils-gdb/ld/emulparams/armelf_linux_fdpiceabi.sh`
Purpose: FDPIC EABI ARM Linux configuration. Key config: sources EABI config, switches output formats to FDPIC and adds `.rofixup` list symbols. Dependencies/integration: enables FDPIC-specific reloc/fixup sections on top of EABI. Risks/study: FDPIC changes ABI and loader expectations substantially despite small diff size.

## `sources/binutils-gdb/ld/emulparams/armelf_nbsd.sh`
Purpose: NetBSD-style ARM ELF. Key config: sources `armelf.sh`, sets page size/text start, `TARGET2_TYPE=got-rel`, and unsets embedded/stack defaults. Dependencies/integration: lighter userland conversion of the embedded base. Risks/study: no interpreter path is shown here, so any runtime loader configuration must come from elsewhere or defaults.

## `sources/binutils-gdb/ld/emulparams/armelf_phoenix.sh`
Purpose: Phoenix OS ARM variant. Key config: sources `armelf.sh`, sets common page size, text start `0x1000`, `TARGET2_TYPE=got-rel`, and unsets embedded stack assumptions. Dependencies/integration: another userland-oriented wrapper over embedded ARM baseline. Risks/study: very thin file; most behavior is inherited.

## `sources/binutils-gdb/ld/emulparams/armelf_vxworks.sh`
Purpose: VxWorks ARM ELF configuration. Key config: sources `armelf.sh`, switches format strings to VxWorks, keeps max page size, then sources `vxworks.sh` for init/fini/tls/runtime symbol conventions. Dependencies/integration: combines ARM ELF and VxWorks linker-script policy. Risks/study: VxWorks conventions are mostly injected indirectly from the common fragment.

## `sources/binutils-gdb/ld/emulparams/armelfb.sh`
Purpose: Big-endian ARM embedded wrapper. Key config: sources `armelf.sh`, overrides `OUTPUT_FORMAT` to `elf32-bigarm`. Dependencies/integration: endian-only specialization. Risks/study: inherited `BIG_OUTPUT_FORMAT`/`LITTLE_OUTPUT_FORMAT` already exist; this file changes the default only.

## `sources/binutils-gdb/ld/emulparams/armelfb_fbsd.sh`
Purpose: Big-endian FreeBSD ARM wrapper. Key config: sources `armelf_fbsd.sh`, sets big-endian output. Dependencies/integration: combines FreeBSD userland logic with BE default. Risks/study: same inherited-policy caveat.

## `sources/binutils-gdb/ld/emulparams/armelfb_fuchsia.sh`
Purpose: Big-endian Fuchsia ARM wrapper. Key config: sources `armelf_fuchsia.sh`, sets `OUTPUT_FORMAT` to `$BIG_OUTPUT_FORMAT`. Dependencies/integration: endian override only. Risks/study: depends on prior file having correctly defined `BIG_OUTPUT_FORMAT`.

## `sources/binutils-gdb/ld/emulparams/armelfb_linux.sh`
Purpose: Big-endian Linux ARM wrapper. Key config: sources `armelf_linux.sh`, defaults to big-endian output. Dependencies/integration: endian-specific Linux ARM. Risks/study: no EABI sections unless using the EABI wrapper variant.

## `sources/binutils-gdb/ld/emulparams/armelfb_linux_eabi.sh`
Purpose: Big-endian Linux ARM EABI wrapper. Key config: sources `armelf_linux_eabi.sh`, overrides default output to big-endian. Dependencies/integration: endian plus EABI exception-table behavior. Risks/study: thin wrapper over an ABI-critical base.

## `sources/binutils-gdb/ld/emulparams/armelfb_linux_fdpiceabi.sh`
Purpose: Big-endian Linux ARM FDPIC EABI wrapper. Key config: sources FDPIC EABI config and sets big-endian FDPIC output. Dependencies/integration: endian specialization of FDPIC ARM. Risks/study: only output format changes here, but loader ABI is inherited from FDPIC base.

## `sources/binutils-gdb/ld/emulparams/armelfb_nbsd.sh`
Purpose: Big-endian NetBSD ARM wrapper. Key config: sources `armelf_nbsd.sh`, sets big-endian output. Dependencies/integration: simple endian override. Risks/study: mostly inherited behavior.

## `sources/binutils-gdb/ld/emulparams/armnto.sh`
Purpose: QNX Neutrino ARM ELF configuration. Key config: ARM ELF layout with `TEXT_START_ADDR=0x00100000`, shared-script generation, simulator stack, no small data, and `EXTRA_EM_FILE=armelf`. Dependencies/integration: QNX flavor without explicit interpreter path in this snippet. Risks/study: compared with Linux/FreeBSD, this stays more embedded-like (`STACK_ADDR`, `ENTRY=_start`).

## `sources/binutils-gdb/ld/emulparams/armpe.sh`
Purpose: ARM PE/COFF configuration. Key config: `OUTPUT_FORMAT="pei-arm-little"`, relocatable `pe-arm-little`, PE template, underscore symbol prefix, page size. Dependencies/integration: Windows-style ARM target, distinct from WinCE variant. Risks/study: no auto-import flag here, unlike some PE configs.

## `sources/binutils-gdb/ld/emulparams/avr1.sh`
Purpose: AVR architecture class 1 linker parameters. Key config: embedded ELF, `ARCH=avr:1`, flash/data sizes, `DATA_ORIGIN=0x800060`, `DATA_LENGTH=0`, EEPROM/fuse/lock/signature region lengths, `EXTRA_EM_FILE=avrelf`. Dependencies/integration: one of many memory-map-only AVR variants using the same template/backend. Risks/study: AVR differentiation is primarily through memory geometry, not script/template changes.

## `sources/binutils-gdb/ld/emulparams/avr2.sh`
Purpose: AVR class 2 parameters. Key config: same AVR template with `ARCH=avr:2`, `TEXT_LENGTH=8K`, nonzero `DATA_LENGTH=0xffa0`. Dependencies/integration: variant of `avrelf` backend. Risks/study: careful comparison of data origin/length across AVR files matters for device mapping.

## `sources/binutils-gdb/ld/emulparams/avr25.sh`
Purpose: AVR class 25 parameters. Key config: same map as `avr2.sh` but `ARCH=avr:25`. Dependencies/integration: architecture code distinguishes backend behavior. Risks/study: identical memory map does not mean identical instruction-set/relaxation behavior.

## `sources/binutils-gdb/ld/emulparams/avr3.sh`
Purpose: AVR class 3 parameters. Key config: `TEXT_LENGTH=128K`, same data origin/length and fuse regions. Dependencies/integration: embedded AVR ELF via `avrelf`. Risks/study: flash-size change is the notable difference.

## `sources/binutils-gdb/ld/emulparams/avr31.sh`
Purpose: AVR class 31 parameters. Key config: same as `avr3.sh` with `ARCH=avr:31`. Dependencies/integration: separate architecture subtype. Risks/study: memory map similarity hides ISA-subtype differences.

## `sources/binutils-gdb/ld/emulparams/avr35.sh`
Purpose: AVR class 35 parameters. Key config: `TEXT_LENGTH=64K`, common AVR map otherwise. Dependencies/integration: same template/backend. Risks/study: flash size is the main knob.

## `sources/binutils-gdb/ld/emulparams/avr4.sh`
Purpose: AVR class 4 parameters. Key config: small `TEXT_LENGTH=8K`, standard AVR data/fuse regions. Dependencies/integration: embedded AVR setup. Risks/study: another pure memory-geometry specialization.

## `sources/binutils-gdb/ld/emulparams/avr5.sh`
Purpose: AVR class 5 parameters. Key config: `TEXT_LENGTH=128K`, otherwise standard AVR map. Dependencies/integration: same `avrelf` extra emulation. Risks/study: compare with `avr51`/`avr6` for differing RAM origins.

## `sources/binutils-gdb/ld/emulparams/avr51.sh`
Purpose: AVR class 51 parameters. Key config: `TEXT_LENGTH=128K`, `DATA_ORIGIN=0x800100`, `DATA_LENGTH=0xff00`, shifting RAM window relative to earlier AVR classes. Dependencies/integration: same template. Risks/study: RAM origin shift is likely ABI/device-specific and easy to miss.

## `sources/binutils-gdb/ld/emulparams/avr6.sh`
Purpose: AVR class 6 parameters. Key config: `TEXT_LENGTH=1024K`, `DATA_ORIGIN=0x800200`, `DATA_LENGTH=0xfe00`. Dependencies/integration: high-capacity AVR layout. Risks/study: largest flash variant in this block; offset changes likely match device register gaps.

## `sources/binutils-gdb/ld/emulparams/avrtiny.sh`
Purpose: AVR tiny-family parameters. Key config: `ARCH=avr:100`, tiny flash/data sizes, `DATA_ORIGIN=0x0800040`, `RODATA_PM_OFFSET=0x4000`, config-region naming (`FUSE_NAME=config`) and small fuse/lock/signature sizes. Dependencies/integration: specialized tiny-family map over common AVR backend. Risks/study: `FUSE_NAME` differs from normal `fuse`, and program-memory rodata offset is unique.

## `sources/binutils-gdb/ld/emulparams/avrxmega1.sh`
Purpose: AVR XMEGA1 parameters. Key config: `ARCH=avr:101`, large flash, `DATA_ORIGIN=0x802000`, standard AVR XMEGA fuse/EEPROM sizes. Dependencies/integration: xmega-specific memory map via `avrelf`. Risks/study: note the 0x802000 RAM origin.

## `sources/binutils-gdb/ld/emulparams/avrxmega2.sh`
Purpose: AVR XMEGA2 parameters. Key config: same base map as XMEGA1 plus `MAYBE_FLMAP=1`, signaling optional flash mapping support. Dependencies/integration: shared with `_flmap` derivative. Risks/study: `MAYBE_FLMAP` suggests later script logic can branch on this flag.

## `sources/binutils-gdb/ld/emulparams/avrxmega2_flmap.sh`
Purpose: AVR XMEGA2 explicit flash-mapping variant. Key config: duplicates `avrxmega2.sh` then adds `HAVE_FLMAP=1`, rodata VMA/length/offset, flash start, and `FLMAP_MASK=0x1`. Dependencies/integration: intentionally self-contained copy plus FLMAP extensions. Risks/study: duplication means base changes must be kept in sync manually, which the comment explicitly hints at.

## `sources/binutils-gdb/ld/emulparams/avrxmega3.sh`
Purpose: AVR XMEGA3 parameters. Key config: `ARCH=avr:103`, `RODATA_PM_OFFSET=0x8000`, otherwise same large-xmega memory shape. Dependencies/integration: common AVR backend. Risks/study: rodata-in-program-memory handling differs from neighboring XMEGA variants.

## `sources/binutils-gdb/ld/emulparams/avrxmega4.sh`
Purpose: AVR XMEGA4 parameters. Key config: like XMEGA2 with `MAYBE_FLMAP=1`. Dependencies/integration: base for `_flmap` derivative. Risks/study: again, optional flash mapping is signaled but not enabled here.

## `sources/binutils-gdb/ld/emulparams/avrxmega4_flmap.sh`
Purpose: AVR XMEGA4 explicit FLMAP variant. Key config: copied base plus `HAVE_FLMAP=1`, rodata mapping parameters, `RODATA_FLASH_START=96K`, `FLMAP_MASK=0x3`. Dependencies/integration: separate self-contained variant. Risks/study: manual duplication carries maintenance risk.

## `sources/binutils-gdb/ld/emulparams/avrxmega5.sh`
Purpose: AVR XMEGA5 parameters. Key config: large flash/data map, `ARCH=avr:105`, standard fuse regions. Dependencies/integration: same embedded AVR backend. Risks/study: no special FLMAP/rodata flags here.

## `sources/binutils-gdb/ld/emulparams/avrxmega6.sh`
Purpose: AVR XMEGA6 parameters. Key config: `ARCH=avr:106`, same large memory layout as XMEGA5. Dependencies/integration: common AVR setup. Risks/study: architecture subtype alone is the differentiator.

## `sources/binutils-gdb/ld/emulparams/avrxmega7.sh`
Purpose: AVR XMEGA7 parameters. Key config: `ARCH=avr:107`, same large XMEGA geometry. Dependencies/integration: template reuse over architecture subtype. Risks/study: identical map across several files means backend subtype handling matters elsewhere.

## `sources/binutils-gdb/ld/emulparams/call_nop.sh`
Purpose: Injects x86 `-z call-nop=*` option help and parsing into generated emulation code. Important symbols: `PARSE_AND_LIST_OPTIONS_CALL_NOP`, `PARSE_AND_LIST_ARGS_CASE_Z_CALL_NOP`, default `CALL_NOP_BYTE=0x67`, and mutations of `params.call_nop_as_suffix`/`params.call_nop_byte`. Dependencies/integration: concatenated into emulation C fragments by `genscripts.sh`/templates. Risks/study: parsing accepts named and numeric prefix/suffix forms; malformed numbers are fatal.

## `sources/binutils-gdb/ld/emulparams/cet.sh`
Purpose: Adds x86 CET-related `-z` options (`ibtplt`, `ibt`, `shstk`, `cet-report=`). Important symbols: parser/help fragments updating `params.ibtplt`, `params.ibt`, `params.shstk`, and `params.cet_report`. Dependencies/integration: sourced by x86 emulations to splice CLI support into generated code. Risks/study: report modes combine bitflags; behavior defaults are elsewhere.

## `sources/binutils-gdb/ld/emulparams/crisaout.sh`
Purpose: CRIS a.out embedded/no-MMU configuration. Key config: `SCRIPT_NAME=crisaout`, `OUTPUT_FORMAT="a.out-cris"`, tiny page size, `TEXT_START_ADDR=0`, `ARCH=cris`. Dependencies/integration: old a.out target, not ELF. Risks/study: no shared-library or modern ELF assumptions apply.

## `sources/binutils-gdb/ld/emulparams/criself.sh`
Purpose: Embedded CRIS ELF configuration with many compatibility symbols and startup conventions. Key config: underscore labels, startup section placement, custom `__start` resolution, numerous `__Stext/__Etext/__Sdata/__Edata/__Sbss/__Ebss` symbols, init/fini/ctor/dtor symbol blocks, extra simulator symbols, `NO_SMALL_DATA=yes`. Dependencies/integration: richer script customization for no-MMU ELF targets. Risks/study: many “smuggled” symbol definitions are placed via unconventional variables; there is also an apparent duplicate `CTOR_END` assignment where the second block looks like DTOR end logic.

## `sources/binutils-gdb/ld/emulparams/crislinux.sh`
Purpose: Linux/MMU CRIS ELF configuration. Key config: shared-script generation, text/data/bss symbol provisioning, text start `0x80000`, common/max page sizes, `NO_SMALL_DATA=yes`. Dependencies/integration: userland simplification of the embedded CRIS ELF setup. Risks/study: comments note `--gc-sections` implications for start symbols; this file intentionally avoids some embedded tricks.

## `sources/binutils-gdb/ld/emulparams/cskyelf.sh`
Purpose: Embedded C-SKY ELF configuration. Key config: little-endian default, big-endian alternative, page sizes, `TEXT_START_ADDR=0x60000000`, `DATA_ADDR=0x20000000`, default stack/heap/exit symbols, relocation checking, attributes section, `EXTRA_EM_FILE=cskyelf`, `EMBEDDED=yes`, `NOP=0`. Dependencies/integration: script template plus C-SKY-specific extra emulation. Risks/study: fixed simulator-style addresses and explanatory NOP comment are architecture-specific; duplicated `KEEP (*(.csky.attributes))` looks intentional but is worth checking.

## `sources/binutils-gdb/ld/emulparams/cskyelf_linux.sh`
Purpose: Linux C-SKY ELF configuration. Key config: same format/attributes baseline but userland `TEXT_START_ADDR=0x8000`, unsets `EMBEDDED` and `ENTRY`, enables shared/PIE/combreloc generation, `COMMONPAGESIZE`, and bss symbols use `__bss_start__/__bss_end__`. Dependencies/integration: Linuxized variant over the same backend. Risks/study: `GENERATE_SHLIB_SCRIPT` is assigned twice; harmless but a minor maintainability smell.

## `sources/binutils-gdb/ld/emulparams/d10velf.sh`
Purpose: D10V embedded ELF layout. Key config: `SCRIPT_NAME=elfd10v`, fixed text/readonly addresses, `ARCH=d10v`, `MAXPAGESIZE=32`, `EMBEDDED=t`. Dependencies/integration: generic ELF template with fixed memory map. Risks/study: uses `t` rather than `yes` for `EMBEDDED`, reflecting shell truthiness assumptions.

## `sources/binutils-gdb/ld/emulparams/d30v_e.sh`
Purpose: D30V generic “everything in emem” configuration. Key config: generic template, explicit text/data/emem/EIT addresses and sizes, memory-region bindings all to `emem`, and section permission strings. Dependencies/integration: relies on `generic` script template and `genelf` extra emulation. Risks/study: memory-region names and permissions are script-generation inputs, not mere comments.

## `sources/binutils-gdb/ld/emulparams/d30v_o.sh`
Purpose: D30V split text/data memory configuration. Key config: same address map as `d30v_e.sh` but `TEXT_MEMORY=text`, `DATA_MEMORY=data`, `BSS_MEMORY=data`, and section permission annotations differ. Dependencies/integration: alternative board/profile layout over the same generic template. Risks/study: small diff materially changes memory placement.

## `sources/binutils-gdb/ld/emulparams/d30velf.sh`
Purpose: D30V larger-capacity generic configuration. Key config: same template and address model as above, but `TEXT_SIZE`/`DATA_SIZE` are `2000K`. Dependencies/integration: another board memory profile. Risks/study: size-only changes still alter overflow and placement behavior significantly.

## `sources/binutils-gdb/ld/emulparams/dt-relr.sh`
Purpose: Adds `-z pack-relative-relocs` / `-z nopack-relative-relocs` support and marks emulation as `HAVE_DT_RELR=yes`. Important symbols: help/parser fragments mutating `link_info.enable_dt_relr`. Dependencies/integration: sourced by ELF emulations that opt into DT_RELR packing support. Risks/study: command-line exposure is opt-in per emulation via `source_sh`, not global.

## `sources/binutils-gdb/ld/emulparams/dynamic_undefined_weak.sh`
Purpose: Adds `-z dynamic-undefined-weak` and `-z nodynamic-undefined-weak` option support. Important symbols: parser/help fragments updating `link_info.dynamic_undefined_weak`. Dependencies/integration: sourced by emulations that expose this ELF policy. Risks/study: pure CLI fragment; defaults live elsewhere.

## `sources/binutils-gdb/ld/emulparams/elf32_dlx.sh`
Purpose: DLX generic embedded ELF configuration. Key config: `SCRIPT_NAME=dlx`, generic template, `OUTPUT_FORMAT="elf32-dlx"`, zero text start, page size 1, `EMBEDDED=yes`. Dependencies/integration: minimalist generic ELF target. Risks/study: almost all policy comes from template defaults.

## `sources/binutils-gdb/ld/emulparams/elf32_sparc.sh`
Purpose: Base 32-bit SPARC ELF configuration. Key config: ELF format, `TEXT_START_ADDR=0x10000`, page sizes, alignment, `GENERATE_SHLIB_SCRIPT=yes`, `GENERATE_PIE_SCRIPT=yes`, `NOP=0x01000000`, `NO_SMALL_DATA=yes`. Dependencies/integration: base for Solaris/VxWorks variants. Risks/study: comment explicitly warns sibling files source this one, so changes ripple.

## `sources/binutils-gdb/ld/emulparams/elf32_sparc_sol2.sh`
Purpose: Solaris 2 SPARC ELF variant. Key config: sources SPARC base and `solaris2.sh`, sets `EXTRA_EM_FILE=solaris2`, Solaris-specific output format and interpreter `/usr/lib/ld.so.1`. Dependencies/integration: combines generic SPARC ELF with Solaris ABI symbols and PIE support from shared fragment. Risks/study: Solaris local-symbol requirements come indirectly from `solaris2.sh`.

## `sources/binutils-gdb/ld/emulparams/elf32_sparc_vxworks.sh`
Purpose: VxWorks SPARC variant. Key config: sources SPARC base, overrides output format, unsets `DATA_PLT`, then sources `vxworks.sh`. Dependencies/integration: inherits VxWorks init/fini/TLS conventions. Risks/study: `unset DATA_PLT` changes PLT/data placement behavior beyond the visible format change.

## `sources/binutils-gdb/ld/emulparams/elf32_spu.sh`
Purpose: SPU ELF embedded configuration. Key config: interrupt section, optional `.interp`, stack symbol, no small data, embedded mode, `MAXPAGESIZE=0x80`, custom `.toe`, `.note.spu_name`, `._ea`, and `.fixup` sections. Dependencies/integration: uses `EXTRA_EM_FILE=spuelf`; tailored script layout for SPU local-store execution. Risks/study: section set is highly specialized and likely paired with overlay/ICache helpers elsewhere in the tree.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_be.sh`
Purpose: Big-endian TIC6X wrapper. Key config: sources little-endian base and overrides `OUTPUT_FORMAT` to `elf32-tic6x-be`. Dependencies/integration: thin specialization. Risks/study: base file also sets `BIG_OUTPUT_FORMAT`, so this selects the default target endianness.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_be.sh`
Purpose: Big-endian ELF-named TIC6X wrapper. Key config: sources base and sets `OUTPUT_FORMAT="elf32-tic6x-elf-be"`. Dependencies/integration: distinct BFD format naming for ELF-specific variant. Risks/study: small string differences can select different backends.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_elf_le.sh`
Purpose: Little-endian ELF-named TIC6X wrapper. Key config: sources base, sets ELF-specific little/big format names. Dependencies/integration: same backend family with alternate target names. Risks/study: format strings, not template logic, distinguish this from `elf32_tic6x_le.sh`.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_le.sh`
Purpose: Core TIC6X ELF configuration with DSBT/GOT/exception-table handling. Key config: shared-script generation, target-dependent `TEXT_START_ADDR`, special `.got` for uClinux, `__c6xabi_DSBT_BASE`, named near/far data sections, C6X exception tables, optional heap/stack sections for `*-elf`, attributes section. Dependencies/integration: base for several TIC6X variants and ABIs. Risks/study: behavior branches on `$target` and `${RELOCATING-0}`; DSBT and near/far section naming are ABI-significant.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_linux_be.sh`
Purpose: Big-endian Linux TIC6X wrapper. Key config: sources base and sets `OUTPUT_FORMAT="elf32-tic6x-linux-be"`. Dependencies/integration: thin format rename over the common TIC6X logic. Risks/study: Linux-specific behavior is mostly already in the base’s `$target` cases.

## `sources/binutils-gdb/ld/emulparams/elf32_tic6x_linux_le.sh`
Purpose: Little-endian Linux TIC6X wrapper. Key config: sources base, sets Linux LE/BE format names. Dependencies/integration: format-level Linux variant. Risks/study: again, format naming is central.

## `sources/binutils-gdb/ld/emulparams/elf32_x86_64.sh`
Purpose: x32 ABI (`i386:x64-32`) ELF configuration. Key config: sources many x86 option fragments (`plt_unwind`, CET, call-nop, DT_RELR, ISA level, etc.), sets `ELFSIZE=32`, x32 output format, shared/PIE generation, large sections, GOT/PLT/TLS reloc sections, native/libpath detection, and Linux `LIBPATH_SUFFIX=x32`. Dependencies/integration: generated emulation code gets extensive CLI support from sourced fragments. Risks/study: x32 is a hybrid ABI; `ARCH="i386:x64-32"` and `LIBPATH_SUFFIX_SKIP=64` are the crucial details.

## `sources/binutils-gdb/ld/emulparams/elf32am33lin.sh`
Purpose: MN10300 Linux ELF configuration. Key config: output format `elf32-am33lin`, text start `0x8000000`, page size constants, `ARCH=mn10300`, `NOP=0xcbcb`, shared-script generation. Dependencies/integration: straightforward Linux userland target. Risks/study: very small file, so most behavior is template/default driven.

## `sources/binutils-gdb/ld/emulparams/elf32b4300.sh`
Purpose: Embedded big-endian MIPS R4300 configuration. Key config: `EMBEDDED=yes`, sources `elf32bmip.sh`, changes `TEXT_START_ADDR=0xa0020000`, unsets shared-text start, forces `_DYNAMIC_LINK = 0` and `DYNAMIC_LINK=false`. Dependencies/integration: specialized embedded wrapper over generic MIPS ELF. Risks/study: explicitly disables dynamic linking and alters text start into KSEG space.

## `sources/binutils-gdb/ld/emulparams/elf32bfin.sh`
Purpose: Blackfin ELF embedded baseline. Key config: `TEXT_START_ADDR=0`, page sizes, `ARCH=bfin`, shared-script generation, `EMBEDDED=yes`, underscore labels, `EXTRA_EM_FILE=bfin`. Dependencies/integration: base for FDPIC Blackfin variant. Risks/study: minimal baseline; many advanced behaviors come from wrappers.

## `sources/binutils-gdb/ld/emulparams/elf32bfinfd.sh`
Purpose: Blackfin FDPIC configuration. Key config: sources `elf32bfin.sh`, switches to FDPIC output format, unsets stack/embedded mode, enables shared/PIE, adds `.rofixup`, explicit L1/L2 memory sections at fixed addresses, clears `OTHER_GOT_SYMBOLS`. Dependencies/integration: FDPIC ABI plus fixed memory banking. Risks/study: hard-coded memory addresses must stay synchronized with loader/kernel, as comment notes.

## `sources/binutils-gdb/ld/emulparams/elf32bmip.sh`
Purpose: Core 32-bit big-endian MIPS ELF configuration. Key config: format triplet, conditional `DATA_ADDR`, MIPS-specific readonly sections (`.MIPS.abiflags`, `.reginfo`, `.MIPS.xhash`), dynamic reloc collation into `.rel.dyn`, `_gp` placement, `.got/.got.plt` handling with RELRO split, small-data sections, magic symbols, debug sections, shared/PIE generation, `EXTRA_EM_FILE=mipself`. Dependencies/integration: major base reused by many MIPS variants. Risks/study: MIPS GOT/GP rules and RELRO split are central ABI/layout behavior; comments explain why `.got.plt` is kept separate.

## `sources/binutils-gdb/ld/emulparams/elf32bmipn32-defs.sh`
Purpose: Shared definitions for MIPS N32 and related 64-bit emulations. Key config: chooses `ELFSIZE` from `EMULATION_NAME`, native/libpath detection, `LIBPATH_SUFFIX=$ELFSIZE`, shared/PIE generation, MIPS GOT/GP/dynreloc handling, small-data sections, magic symbols, `.interp`/`.MIPS.abiflags`/`.MIPS.xhash`/`.reginfo`, and discard of unsupported `.MIPS.content*`/`.MIPS.events*`. Dependencies/integration: sourced by multiple n32/64/traditional MIPS variants. Risks/study: shell-case logic on `EMULATION_NAME` is a control point and can hard-fail for unhandled names.

## `sources/binutils-gdb/ld/emulparams/elf32bmipn32.sh`
Purpose: N32 big-endian MIPS IRIX-style configuration. Key config: switches formats to `elf32-nbigmips`, sets shared-text start, common page size, defines IRIX symbols like `__elf_header` and `__program_header_table`, makes rodata writable, `EXTRA_EM_FILE=irix`. Dependencies/integration: extends n32 shared defs with IRIX ABI quirks. Risks/study: writable rodata is explicitly a workaround for IRIX linker/runtime expectations.

## `sources/binutils-gdb/ld/emulparams/elf32briscv.sh`
Purpose: Big-endian RV32 wrapper. Key config: sources little-endian RV32 defs and overrides `OUTPUT_FORMAT` to `elf32-bigriscv`. Dependencies/integration: endian-only specialization. Risks/study: other ABI defaults come entirely from the little-endian base.

## `sources/binutils-gdb/ld/emulparams/elf32briscv_ilp32.sh`
Purpose: Big-endian RV32 ILP32 wrapper. Key config: sources `elf32lriscv_ilp32.sh`, sets big-endian output. Dependencies/integration: endian variant of ILP32 ABI. Risks/study: library path suffix logic is inherited.

## `sources/binutils-gdb/ld/emulparams/elf32briscv_ilp32f.sh`
Purpose: Big-endian RV32 ILP32F wrapper. Key config: sources `elf32lriscv_ilp32f.sh`, sets big-endian output. Dependencies/integration: endian-specific floating-point ABI variant. Risks/study: ABI differentiation is elsewhere.

## `sources/binutils-gdb/ld/emulparams/elf32bsmip.sh`
Purpose: Big-endian MIPS IRIX-style wrapper with entry symbol. Key config: sources `elf32bmip.sh`, sets `ENTRY=__start`, `EXTRA_EM_FILE=irix`. Dependencies/integration: small IRIX-oriented specialization of 32-bit big-endian MIPS. Risks/study: only two assignments, but both are ABI-relevant.

## `sources/binutils-gdb/ld/emulparams/elf32btsmip.sh`
Purpose: Traditional-ABI big-endian MIPS variant. Key config: sources `elf32bmip.sh`, changes formats to traditional names, unsets `DATA_ADDR`, zeroes `SHLIB_TEXT_START_ADDR`, sets `ENTRY=__start`, and rearranges `.got.plt`/`.plt` proximity by reusing `INITIAL_READWRITE_SECTIONS`. Dependencies/integration: targets microMIPS/ADDIUPC constraint per comment. Risks/study: section ordering tweaks are subtle but necessary for instruction-range limits.

## `sources/binutils-gdb/ld/emulparams/elf32btsmip_fbsd.sh`
Purpose: FreeBSD traditional big-endian MIPS wrapper. Key config: sources `elf32btsmip.sh` and `elf_fbsd.sh`, swaps formats to FreeBSD names. Dependencies/integration: combines FreeBSD interpreter settings with trad MIPS ABI. Risks/study: mostly inherited logic.

## `sources/binutils-gdb/ld/emulparams/elf32btsmipn32.sh`
Purpose: Traditional N32 big-endian MIPS configuration. Key config: sources n32 defs, changes format names, adds mips16 text sections and `.gptab.*` sections. Dependencies/integration: trad-N32 specialization of shared MIPS n32 definitions. Risks/study: much leaner than non-trad n32 file because IRIX extras are absent.

## `sources/binutils-gdb/ld/emulparams/elf32btsmipn32_fbsd.sh`
Purpose: FreeBSD traditional N32 big-endian MIPS wrapper. Key config: sources `elf32ltsmipn32.sh` and `elf_fbsd.sh`, then overrides to big-endian FreeBSD format names. Dependencies/integration: relies on little-endian trad-n32 base plus output renaming. Risks/study: sourcing the little-endian-named base is non-obvious but works because that file itself sources common trad-n32 logic.

## `sources/binutils-gdb/ld/emulparams/elf32cr16.sh`
Purpose: CR16 embedded ELF config. Key config: `SCRIPT_NAME=elf32cr16`, `OUTPUT_FORMAT="elf32-cr16"`, `ARCH=cr16`, `ENTRY=_start`, `EXTRA_EM_FILE=cr16elf`, `EMBEDDED=yes`. Dependencies/integration: straightforward embedded target. Risks/study: most behavior is in template/backend.

## `sources/binutils-gdb/ld/emulparams/elf32crx.sh`
Purpose: CRX ELF config. Key config: `SCRIPT_NAME=elf32crx`, `OUTPUT_FORMAT="elf32-crx"`, `ARCH=crx`, `ENTRY=_start`, `EXTRA_EM_FILE=crxelf`. Dependencies/integration: non-embedded flag absent here. Risks/study: very small, backend-driven.

## `sources/binutils-gdb/ld/emulparams/elf32ebmip.sh`
Purpose: Embedded big-endian MIPS wrapper alias. Key config: `EMBEDDED=yes`, sources `elf32bmip.sh`. Dependencies/integration: same as base MIPS config but with embedded mode forced. Risks/study: no direct overrides beyond embeddedness.

## `sources/binutils-gdb/ld/emulparams/elf32ebmipvxworks.sh`
Purpose: VxWorks big-endian MIPS configuration. Key config: sources `elf32bmip.sh`, changes formats to VxWorks names, splits `.rdata` into RO/RW placements, unsets `_gp` logic, shared-text start, text dynamic, and data addr, then sources `vxworks.sh`. Dependencies/integration: adapts generic MIPS ELF to VxWorks’s library/content expectations. Risks/study: `.rdata` dual placement is a notable VxWorks quirk.

## `sources/binutils-gdb/ld/emulparams/elf32elmip.sh`
Purpose: Embedded little-endian MIPS wrapper. Key config: `EMBEDDED=yes`, sources `elf32lmip.sh`. Dependencies/integration: LE analog of `elf32ebmip.sh`. Risks/study: behavior inherited almost entirely.

## `sources/binutils-gdb/ld/emulparams/elf32elmipvxworks.sh`
Purpose: VxWorks little-endian MIPS configuration. Key config: sources `elf32bmip.sh`, switches to LE VxWorks formats, unsets MIPS GOT symbol logic/data addr/shared text, then sources `vxworks.sh`. Dependencies/integration: same VxWorks policy as BE variant with LE default. Risks/study: starts from big-endian base then overrides format strings.

## `sources/binutils-gdb/ld/emulparams/elf32epiphany.sh`
Purpose: Generic Epiphany ELF embedded configuration. Key config: MMR/IVT addresses, dynamic `TEXT_START_ADDR` using `___text_start`, executable symbols for heap/stack, `OTHER_SDATA_SECTIONS` alignment, `WRITABLE_RODATA`, page size 1, `NO_REL_RELOCS`. Dependencies/integration: specialized embedded script assumptions for Epiphany local memories. Risks/study: many commented alternatives indicate layout sensitivity; text start is symbol-overridable.

## `sources/binutils-gdb/ld/emulparams/elf32epiphany_4x4.sh`
Purpose: Epiphany 4x4 specific configuration. Key config: custom script name and extra emulation, stripped-out generic section symbols, `TEXT_START_ADDR=0x40`, `NOP=0x01a2`, `NO_SMALL_DATA=yes`, IVT settings, `MAXPAGESIZE=1`. Dependencies/integration: board-specific variant. Risks/study: file retains many commented experiments, indicating fragile layout constraints.

## `sources/binutils-gdb/ld/emulparams/elf32fr30.sh`
Purpose: FR30 generic ELF configuration. Key config: generic template, `OUTPUT_FORMAT="elf32-fr30"`, `TEXT_START_ADDR=0x10000`, `ENTRY=_start`, `EMBEDDED=yes`, `NOP=0x9fa09fa0`, stack symbol. Dependencies/integration: simple embedded target. Risks/study: stack is hard-coded via `OTHER_SYMBOLS`.

## `sources/binutils-gdb/ld/emulparams/elf32frv.sh`
Purpose: FR-V generic ELF configuration. Key config: embedded target, end/data symbols, stack address, `_gp` setup, `.rofixup` section, `OTHER_EXCLUDE_FILES='*frvend.o'`. Dependencies/integration: generic template with FR-V-specific GP and fixup handling. Risks/study: exclude-file behavior is notable and may affect endfile selection.

## `sources/binutils-gdb/ld/emulparams/elf32frvfd.sh`
Purpose: FR-V FDPIC configuration. Key config: sources `elf32frv.sh`, switches format to FDPIC, unsets stack/embedded/extra emulation, enables shared/PIE, clears GOT symbol setup, and makes `.rofixup` expose begin/end labels. Dependencies/integration: FDPIC overlay on FR-V base. Risks/study: unsetting `EXTRA_EM_FILE` means backend/emulation support path changes materially.

## `sources/binutils-gdb/ld/emulparams/elf32ft32.sh`
Purpose: FT32 generic embedded ELF configuration. Key config: `SCRIPT_NAME=ft32`, generic template, `OUTPUT_FORMAT="elf32-ft32"`, zero text start, max page size constant, `ARCH=ft32`, `EMBEDDED=yes`. Dependencies/integration: minimal target descriptor. Risks/study: almost all semantics come from generic ELF script.

## `sources/binutils-gdb/ld/emulparams/elf32ip2k.sh`
Purpose: IP2K embedded ELF configuration. Key config: explicit data/text/GPR addresses, GPR memory region, stack symbol, `.pram`, `.reset`, `.gpr` sections, `WRITABLE_RODATA`, `NO_REL_RELOCS`. Dependencies/integration: specialized memory-region layout for Harvard-style architecture. Risks/study: fixed-address sections are ABI-critical and nonstandard.

## `sources/binutils-gdb/ld/emulparams/elf32iq10.sh`
Purpose: IQ2000 embedded ELF configuration. Key config: generic template, text at `0x80000000`, data at `0x1000`, `_start`, embedded mode, stack symbol. Dependencies/integration: simple memory map. Risks/study: mostly identical to `elf32iq2000.sh` but with fewer ctor/dtor symbols.

## `sources/binutils-gdb/ld/emulparams/elf32iq2000.sh`
Purpose: IQ2000 embedded ELF with ctor/dtor compatibility symbols. Key config: same map as `elf32iq10.sh` plus `CTOR_*` and `DTOR_*` symbol definitions. Dependencies/integration: slight ABI/symbol variation over the same target. Risks/study: constructor naming compatibility may matter for legacy toolchains.

## `sources/binutils-gdb/ld/emulparams/elf32kvx.sh`
Purpose: 32-bit KVX ELF configuration. Key config: `ARCH=kvx`, bundle-NOP encoding, `SCRIPT_NAME=elf`, `EXTRA_EM_FILE=kvxelf`, output format `elf32-kvx`, `TEXT_START_ADDR=0x10000`, shared-script generation, writable rodata. Dependencies/integration: KVX backend with ELF template. Risks/study: bundle-size-aware `NOP` value is architectural.

## `sources/binutils-gdb/ld/emulparams/elf32l4300.sh`
Purpose: Little-endian R4300 wrapper. Key config: sources `elf32b4300.sh`, switches output/big/little format strings. Dependencies/integration: LE embedded MIPS R4300 counterpart. Risks/study: underlying embedded/dynamic-link disable remains inherited.

## `sources/binutils-gdb/ld/emulparams/elf32lm32.sh`
Purpose: LM32 embedded ELF configuration. Key config: `ARCH=lm32`, `OUTPUT_FORMAT="elf32-lm32"`, `MAXPAGESIZE=0x1000`, `EMBEDDED=yes`, `TEXT_START_ADDR=0`, `DYNAMIC_LINK=false`, `ALIGNMENT=4`. Dependencies/integration: base for LM32 FDPIC. Risks/study: explicitly non-dynamic by default.

## `sources/binutils-gdb/ld/emulparams/elf32lm32fd.sh`
Purpose: LM32 FDPIC configuration. Key config: sources `elf32lm32.sh`, switches to FDPIC, unsets stack/dynamic-link/embedded, enables shared/PIE, clears GOT symbols, adds `.rofixup` start/end symbols. Dependencies/integration: FDPIC ABI overlay. Risks/study: many mode switches happen through `unset`, so inherited assumptions are deliberately removed.

## `sources/binutils-gdb/ld/emulparams/elf32lmip.sh`
Purpose: Little-endian MIPS base wrapper. Key config: sources `elf32bmip.sh`, flips default output format to little-endian. Dependencies/integration: LE base for many MIPS variants. Risks/study: comments note sibling files source this one, so changes cascade.

## `sources/binutils-gdb/ld/emulparams/elf32loongarch-defs.sh`
Purpose: Shared 32-bit LoongArch ELF definitions. Key config: `ARCH=loongarch`, `NO_REL_RELOCS=yes`, `EXTRA_EM_FILE=loongarchelf`, `ELFSIZE=32`, native detection, shared/PIE enabled except `*-elf`, page sizes, `SEPARATE_GOTPLT=0`, and `.interp` injection. Dependencies/integration: base for LoongArch32 variants. Risks/study: shared-library support is target-pattern controlled here.

## `sources/binutils-gdb/ld/emulparams/elf32loongarch.sh`
Purpose: 32-bit LoongArch wrapper. Key config: sources defs, sets `OUTPUT_FORMAT="elf32-loongarch"`, and on Linux sets `LIBPATH_SUFFIX=32` for matching emulations. Dependencies/integration: main LoongArch32 Linux/userland entry. Risks/study: multilib path policy is the only additional logic here.

## `sources/binutils-gdb/ld/emulparams/elf32lppc.sh`
Purpose: Little-endian 32-bit PowerPC wrapper. Key config: sources `elf32ppc.sh`, sets `OUTPUT_FORMAT="elf32-powerpcle"`. Dependencies/integration: LE variant of full PPC32 ELF setup. Risks/study: almost all policy is inherited from PPC common/base files.

## `sources/binutils-gdb/ld/emulparams/elf32lppclinux.sh`
Purpose: Little-endian Linux PPC32 variant. Key config: sources `elf32lppc.sh`, moves text start to `0x10000000`, unsets some executable/end symbols, discards `.fixup` when relocating, and defines RELRO `.got1/.got2`. Dependencies/integration: Linux userland PPC32 LE specialization. Risks/study: `OTHER_SECTIONS="/DISCARD/ : { *(.fixup) }"` is conditional on relocating and easy to overlook.

## `sources/binutils-gdb/ld/emulparams/elf32lppcnto.sh`
Purpose: Little-endian PPC32 QNX variant. Key config: sources `elf32ppc.sh`, sets LE output, page size constant, text start `0x48040000`. Dependencies/integration: minimal QNX-oriented wrapper. Risks/study: lacks explicit QNX interpreter data in this snippet.

## `sources/binutils-gdb/ld/emulparams/elf32lppcsim.sh`
Purpose: Little-endian PPC32 simulator-like variant. Key config: sources `elf32lppc.sh`, sets text start `0x10000000`. Dependencies/integration: simple address override. Risks/study: extremely thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf32lr5900.sh`
Purpose: Little-endian MIPS R5900 embedded configuration. Key config: sources MIPS LE base, sets text start `0x0100000`, `ARCH=mips:5900`, `MAXPAGESIZE=128`, `EMBEDDED=yes`, `DYNAMIC_LINK=false`, unsets `DATA_ADDR`, zeroes shared-text start, disables shared scripts. Dependencies/integration: PlayStation-2-era style specialized MIPS target. Risks/study: dynamic linking is deliberately disabled.

## `sources/binutils-gdb/ld/emulparams/elf32lr5900n32.sh`
Purpose: N32 little-endian MIPS R5900 embedded configuration. Key config: sources n32 defs, sets n32 LE formats, R5900 arch, `MAXPAGESIZE=128`, embedded/no dynamic link, adds mips16/gptab sections, unsets data addr/shared-script generation. Dependencies/integration: hybrid of n32 ABI and embedded R5900 constraints. Risks/study: unusual combination; verify downstream support.

## `sources/binutils-gdb/ld/emulparams/elf32lriscv-defs.sh`
Purpose: Shared RV32 ELF definitions. Key config: `ARCH=riscv`, `NO_REL_RELOCS=yes`, shared/PIE enabled except `riscv*-elf`, page sizes, `__DATA_BEGIN__`, `__SDATA_BEGIN__`, `.interp`, computed `__global_pointer$`, `DATA_GOT=" "`, `SEPARATE_GOTPLT=8`. Dependencies/integration: base for multiple RV32 ABI/endian variants. Risks/study: the GP calculation is carefully designed to maximize small-data reach while avoiding rodata relaxation issues.

## `sources/binutils-gdb/ld/emulparams/elf32lriscv.sh`
Purpose: RV32 ILP32D default wrapper. Key config: sources RV32 defs, sets little-endian output, and on Linux uses `LIBPATH_SUFFIX="32/ilp32d 32"`. Dependencies/integration: default RV32 Linux ABI pathing. Risks/study: comment notes ABI omitted from emulation name for compatibility.

## `sources/binutils-gdb/ld/emulparams/elf32lriscv_ilp32.sh`
Purpose: RV32 ILP32 wrapper. Key config: same as base RV32 wrapper but Linux libpath suffix is `32/ilp32 32`. Dependencies/integration: ABI-specific library search policy. Risks/study: only libpath policy differs from ILP32D wrapper in this file.

## `sources/binutils-gdb/ld/emulparams/elf32lriscv_ilp32f.sh`
Purpose: RV32 ILP32F wrapper. Key config: same output format, Linux libpath suffix `32/ilp32f 32`. Dependencies/integration: FP-ABI-specific wrapper. Risks/study: same pattern as above.

## `sources/binutils-gdb/ld/emulparams/elf32lsmip.sh`
Purpose: Little-endian MIPS wrapper with explicit entry. Key config: sources `elf32lmip.sh`, sets `ENTRY=__start`. Dependencies/integration: LE analog of `elf32bsmip.sh`. Risks/study: very small but entry symbol matters.

## `sources/binutils-gdb/ld/emulparams/elf32ltsmip.sh`
Purpose: Traditional little-endian MIPS wrapper. Key config: sources `elf32btsmip.sh`, sets output format to `elf32-tradlittlemips`. Dependencies/integration: LE counterpart of traditional big-endian MIPS. Risks/study: inherits section-ordering quirks from trad BE base.

## `sources/binutils-gdb/ld/emulparams/elf32ltsmip_fbsd.sh`
Purpose: FreeBSD traditional little-endian MIPS wrapper. Key config: sources `elf32ltsmip.sh` and `elf_fbsd.sh`, changes FreeBSD format names. Dependencies/integration: adds FreeBSD interpreter path over trad LE MIPS. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf32ltsmipn32.sh`
Purpose: Traditional little-endian N32 MIPS wrapper. Key config: sources `elf32btsmipn32.sh`, flips format names to little-endian. Dependencies/integration: LE trad-N32 specialization. Risks/study: inherited gptab/mips16 handling remains.

## `sources/binutils-gdb/ld/emulparams/elf32ltsmipn32_fbsd.sh`
Purpose: FreeBSD traditional little-endian N32 MIPS wrapper. Key config: sources `elf32ltsmipn32.sh` and `elf_fbsd.sh`, adjusts format names. Dependencies/integration: FreeBSD plus trad-N32 LE MIPS. Risks/study: mostly inherited behavior.

## `sources/binutils-gdb/ld/emulparams/elf32m32c.sh`
Purpose: M32C embedded ELF configuration. Key config: text start `0x2000`, `ARCH=m32c`, `ENTRY=_start`, `EXTRA_EM_FILE=needrelax`, stack symbol/sentinel unless shared library, `ELFSIZE=32`, max page size 256. Dependencies/integration: target requires relaxation support. Risks/study: shared-library mode disables stack section generation.

## `sources/binutils-gdb/ld/emulparams/elf32mb_linux.sh`
Purpose: Big-endian MicroBlaze Linux ELF configuration. Key config: text/nonpaged start addresses, page sizes, `ARCH=microblaze`, shared/PIE generation, `NO_SMALL_DATA=yes`, `SEPARATE_GOTPLT` expression, `NOP=0x80000000`. Dependencies/integration: Linux userland MicroBlaze baseline. Risks/study: output format string is the big-endian variant.

## `sources/binutils-gdb/ld/emulparams/elf32mbel_linux.sh`
Purpose: Little-endian MicroBlaze Linux ELF configuration. Key config: same as BE file but LE output format and fixed `SEPARATE_GOTPLT=12`. Dependencies/integration: LE counterpart. Risks/study: slight difference between expression vs constant GOTPLT sizing across BE/LE files is worth noting.

## `sources/binutils-gdb/ld/emulparams/elf32mcore.sh`
Purpose: MCore ELF configuration plus custom long option `--base_file`. Key config: embedded ELF, symmetric NOP workaround, bss symbols, simulator stack, and injected parser/help fragments opening `link_info.base_file`. Dependencies/integration: both script parameters and generated emulation C CLI support live here. Risks/study: option parsing directly opens a file and fatal-errors on failure; spelling uses `--base_file`, not hyphenated form.

## `sources/binutils-gdb/ld/emulparams/elf32mep.sh`
Purpose: MEP ELF configuration with many custom section-placement assertions and stack/table symbols. Key config: when relocating, defines data start, `__sdabase`, tiny/based/far section handling, stack tables, heap markers, section overflow assertions, and specialized text/readwrite/bss sections. Dependencies/integration: rich script customization keyed on `${RELOCATING}`. Risks/study: many layout assertions enforce ABI limits; this file is script-logic-heavy relative to most emulparams.

## `sources/binutils-gdb/ld/emulparams/elf32metag.sh`
Purpose: MetaG ELF userland configuration. Key config: shared/PIE, text start `0x10005000`, page sizes, `ENTRY=__start`, `NOP`, `EXTRA_EM_FILE=metagelf`, underscore labels, and fixed `.core_*`/`.internal_memory` sections when relocating. Dependencies/integration: combines generic ELF with MetaG memory-bank placement. Risks/study: special fixed-address sections are only emitted in relocating mode.

## `sources/binutils-gdb/ld/emulparams/elf32microblaze.sh`
Purpose: Embedded MicroBlaze ELF baseline. Key config: script `elfmicroblaze`, big/little output formats, nonpaged text start, alignment, `MAXPAGESIZE=4`, `ARCH=microblaze`, `EMBEDDED=yes`, `NOP=0x80000000`. Dependencies/integration: base for LE wrapper. Risks/study: many stack/data ideas are commented out, indicating template defaults are relied on.

## `sources/binutils-gdb/ld/emulparams/elf32microblazeel.sh`
Purpose: Little-endian MicroBlaze embedded wrapper. Key config: sources `elf32microblaze.sh`, sets LE output as default. Dependencies/integration: endian-only specialization. Risks/study: behavior otherwise inherited.

## `sources/binutils-gdb/ld/emulparams/elf32mipswindiss.sh`
Purpose: MIPS WindISS/Diab-style embedded configuration. Key config: embedded MIPS with large page size, explicit text/data/SDA base symbols, heap/stack/bss symbols, and Diab-specific `.init$NN`/`.fini$NN` concatenation rules. Dependencies/integration: specialized linker-script conventions matching another toolchain. Risks/study: init/fini ordering emulates Diab expectations and is a compatibility-critical detail.

## `sources/binutils-gdb/ld/emulparams/elf32moxie.sh`
Purpose: Big-endian Moxie ELF embedded configuration. Key config: big/little format strings, text start `0x1000`, page size constant, `ARCH=moxie`, `EMBEDDED=yes`, `STACK_ADDR=0x400000`. Dependencies/integration: simple target definition. Risks/study: default output is big-endian here.

## `sources/binutils-gdb/ld/emulparams/elf32mt.sh`
Purpose: MT embedded ELF configuration. Key config: generic template, `OUTPUT_FORMAT="elf32-mt"`, `ENTRY=_start`, stack symbol/sentinel, shared-library stack suppression, `ELFSIZE=32`. Dependencies/integration: straightforward embedded target. Risks/study: stack default is expression-based and disabled for shared links.

## `sources/binutils-gdb/ld/emulparams/elf32or1k.sh`
Purpose: OpenRISC 1000 embedded ELF baseline. Key config: page sizes, vectors section, `NO_REL_RELOCS=yes`, `COMMONPAGESIZE`, `NOP`, `EMBEDDED=yes`. Dependencies/integration: base for Linux wrapper. Risks/study: `.vectors` is forced into readonly startup area.

## `sources/binutils-gdb/ld/emulparams/elf32or1k_linux.sh`
Purpose: Linux OR1K wrapper. Key config: sources base, unsets embedded, enables shared/PIE/combreloc generation, and moves text start to `0x2000`. Dependencies/integration: userland conversion of OR1K baseline. Risks/study: thin but meaningful mode switch.

## `sources/binutils-gdb/ld/emulparams/elf32ppc.sh`
Purpose: Full 32-bit PowerPC ELF emulation atop common PPC logic. Key config: sources `elf32ppccommon.sh` and `plt_unwind.sh`, uses special duplicate `.got`/`.plt`, adds `.glink`, `.rela.branch_lt`, extra relro section, `EXTRA_EM_FILE=ppc32elf`, and optional SPE-handle data-start logic if SPU emulation is present. Dependencies/integration: main PPC32 ELF entry. Risks/study: comments note “magic” `.got`/`.plt` selection in backend code; layout is tightly coupled to PPC emulation implementation.

## `sources/binutils-gdb/ld/emulparams/elf32ppc_fbsd.sh`
Purpose: FreeBSD PPC32 wrapper. Key config: sources `elf32ppc.sh` and `elf_fbsd.sh`, sets `OUTPUT_FORMAT="elf32-powerpc-freebsd"`. Dependencies/integration: FreeBSD interpreter plus PPC32 logic. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf32ppccommon.sh`
Purpose: PLT-agnostic common PPC ELF settings shared by 32/64-bit and VxWorks variants. Key config: dynamic-undefined-weak support, shared/PIE, text/page sizes, stack symbols, small-data symbol behavior depending on shared mode, fixup/got1/got2 RELRO and reloc sections, native/libpath detection with endian-aware suffix selection. Dependencies/integration: foundational PPC emulation policy. Risks/study: libpath-suffix case logic is complex and important for multilib correctness.

## `sources/binutils-gdb/ld/emulparams/elf32ppchaiku.sh`
Purpose: Haiku PPC32 variant. Key config: sources `elf32ppc.sh` and `elf_haiku.sh`, sets `TEXT_START_ADDR=0x200000`, `MAXPAGESIZE=0x1000`, clears `BSS_PLT` and `LIBPATH_SUFFIX`. Dependencies/integration: Haiku runtime loader plus PPC32 layout tweaks. Risks/study: explicit `LIBPATH_SUFFIX=` prevents inherited multilib rules.

## `sources/binutils-gdb/ld/emulparams/elf32ppclinux.sh`
Purpose: Linux PPC32 variant. Key config: sources `elf32ppc.sh`, moves text start, unsets executable/end symbols, discards `.fixup` on relocating, defines `.got1/.got2` RELRO sections. Dependencies/integration: Linux userland wrapper. Risks/study: same structural pattern as little-endian Linux PPC32.

## `sources/binutils-gdb/ld/emulparams/elf32ppcnto.sh`
Purpose: QNX PPC32 variant. Key config: sources `elf32ppc.sh`, sets page size constant and QNX text start `0x48040000`. Dependencies/integration: minimal wrapper. Risks/study: no explicit interpreter info shown.

## `sources/binutils-gdb/ld/emulparams/elf32ppcsim.sh`
Purpose: PPC32 simulator-like variant. Key config: sources `elf32ppc.sh`, sets `TEXT_START_ADDR=0x10000000`. Dependencies/integration: simple address override. Risks/study: mostly inherited.

## `sources/binutils-gdb/ld/emulparams/elf32ppcvxworks.sh`
Purpose: VxWorks PPC32 configuration. Key config: sources common PPC and `plt_unwind`, sets `EXTRA_EM_FILE=ppc32elf`, output format `elf32-powerpc-vxworks`, then sources `vxworks.sh`. Dependencies/integration: VxWorks variant omits the full PPC32 PLT magic file and uses common PPC base. Risks/study: differing source base from `elf32ppc.sh` means PLT section setup is not identical.

## `sources/binutils-gdb/ld/emulparams/elf32ppcwindiss.sh`
Purpose: PPC32 WindISS/Diab-style embedded configuration. Key config: sources `elf32ppc.sh`, forces embedded mode, sets Diab-like text/data/heap/stack symbols, and custom `.init$NN`/`.fini$NN` ordering. Dependencies/integration: compatibility linker-script variant for Diab environment. Risks/study: same init/fini compatibility pattern as MIPS WindISS file.

## `sources/binutils-gdb/ld/emulparams/elf32rl78.sh`
Purpose: RL78 embedded ELF configuration. Key config: text start zero, `ARCH=rl78`, `ELFSIZE=32`, stack expression and sentinel, `__rl78_abs__` symbol unless shared. Dependencies/integration: compact target definition. Risks/study: stack default is disabled in shared-library mode via expression wrapping.

## `sources/binutils-gdb/ld/emulparams/elf32rx.sh`
Purpose: RX embedded ELF configuration. Key config: text start `0x10000000`, stack symbol/sentinel, `EXTRA_EM_FILE=rxelf`, and custom grouped text/readonly/readwrite/bss section class names (`P`, `C_*`, `D_*`, `B_*`). Dependencies/integration: target-specific script section taxonomy. Risks/study: nonstandard section class names are important for runtime/startup compatibility.

## `sources/binutils-gdb/ld/emulparams/elf32rx_linux.sh`
Purpose: RX Linux ELF configuration. Key config: Linux output format, `ENTRY=start`, `EXTRA_EM_FILE=rxlinux`, stack symbol/sentinel, otherwise similar top-level layout to embedded RX. Dependencies/integration: Linux-specific backend/emulation path. Risks/study: still marks `EMBEDDED=yes`, so template assumptions may remain partly embedded-style.

## `sources/binutils-gdb/ld/emulparams/elf32tilegx.sh`
Purpose: 32-bit TILE-Gx ELF configuration. Key config: shared/PIE/combreloc, 64-byte alignment, `SEPARATE_GOTPLT=8`, `LIBPATH_SUFFIX=32`, and fixed interrupt vector sections at high addresses. Dependencies/integration: userland/shared-capable TILE architecture target. Risks/study: hard-coded interrupt vectors are ABI-specific.

## `sources/binutils-gdb/ld/emulparams/elf32tilegx_be.sh`
Purpose: Big-endian 32-bit TILE-Gx wrapper. Key config: sources LE base, sets big-endian output. Dependencies/integration: endian-only specialization. Risks/study: base already defines both endian strings.

## `sources/binutils-gdb/ld/emulparams/elf32tilepro.sh`
Purpose: TILEPro ELF configuration. Key config: allows external `OUTPUT_FORMAT` override, shared/PIE/combreloc, no small data, interrupt vector sections, 64-byte alignment, `SEPARATE_GOTPLT=8`. Dependencies/integration: close cousin of TILE-Gx settings. Risks/study: the optional external `OUTPUT_FORMAT` override is unusual and may affect callers.

## `sources/binutils-gdb/ld/emulparams/elf32vax.sh`
Purpose: VAX ELF configuration. Key config: text start `0x10000` or `0x1000` for `-n/-N`, page size constant, shared-script generation, `NO_SMALL_DATA=yes`, `NOP=0x0101`. Dependencies/integration: simple VAX ELF userland target. Risks/study: `LD_FLAG` directly influences text start.

## `sources/binutils-gdb/ld/emulparams/elf32visium.sh`
Purpose: Visium ELF configuration. Key config: `SCRIPT_NAME=visium`, text/nonpaged text addresses, page size `0x10000`, `DYNAMIC_LINK=false`. Dependencies/integration: non-dynamic ELF target. Risks/study: intentionally disables dynamic linking.

## `sources/binutils-gdb/ld/emulparams/elf32xstormy16.sh`
Purpose: Xstormy16 embedded ELF configuration. Key config: `EXTRA_EM_FILE=needrelax`, alignment 2, `ENTRY=_start`, `EMBEDDED=yes`, `NOP=0`. Dependencies/integration: relaxation-capable backend required. Risks/study: small file, but `needrelax` is the significant backend choice.

## `sources/binutils-gdb/ld/emulparams/elf32xtensa.sh`
Purpose: Xtensa ELF configuration. Key config: undefined default output chosen elsewhere, shared/PIE/combreloc, text-embedded PLT, custom `.got.loc`, exception table/desc sections, `.lit4` handling, and fixed zero-VMA `.xt.*` metadata sections. Dependencies/integration: Xtensa backend plus ELF template. Risks/study: `OUTPUT_FORMAT=undefined` means callers/emulation code must set or derive the actual endianness elsewhere.

## `sources/binutils-gdb/ld/emulparams/elf32z80.sh`
Purpose: Z80 ELF embedded configuration. Key config: `ARCH=z80`, `OUTPUT_FORMAT="elf32-z80"`, `TEXT_START_ADDR=0x100`, `EXTRA_EM_FILE=z80`, page size 1. Dependencies/integration: ELF flavor distinct from COFF `z80.sh`. Risks/study: many AVR-like commented fields are placeholders, not active config.

## `sources/binutils-gdb/ld/emulparams/elf64_aix.sh`
Purpose: IA-64 AIX ELF configuration. Key config: 64-bit ELF, AIX-specific output format, large text/data addresses, shared-script generation, IA-64 bundle NOP, `.IA_64.pltoff`/unwind/opd sections, and custom `LIB_PATH`. Dependencies/integration: ELF-on-AIX style target with special library paths. Risks/study: unlike most AIX files, this is ELF rather than XCOFF.

## `sources/binutils-gdb/ld/emulparams/elf64_ia64.sh`
Purpose: Main IA-64 ELF configuration. Key config: huge text/data base addresses, shared/PIE generation, bundle NOP, conditional PIE `.opd` placement and `.rela.opd`, unwind sections, and small-data ctor/dtor quirks for old Intel C++. Dependencies/integration: base for FreeBSD/VMS derivatives. Risks/study: comments document relaxation interference with `COMMONPAGESIZE`; `.opd` placement is PIE-sensitive.

## `sources/binutils-gdb/ld/emulparams/elf64_ia64_fbsd.sh`
Purpose: FreeBSD IA-64 wrapper. Key config: sources IA-64 base, changes text start, unsets `DATA_ADDR` and small-data ctor/dtor hacks, then sources `elf_fbsd.sh`. Dependencies/integration: FreeBSD-specific address/interpreter adjustments. Risks/study: removing `DATA_ADDR` lets template defaults take over.

## `sources/binutils-gdb/ld/emulparams/elf64_ia64_vms.sh`
Purpose: IA-64 VMS configuration. Key config: `SCRIPT_NAME=ia64vms`, output format `elf64-ia64-vms`, `ARCH=ia64`, `EXTRA_EM_FILE=vms`. Dependencies/integration: VMS-specific emulation code. Risks/study: despite ELF-like format naming, VMS semantics likely diverge substantially.

## `sources/binutils-gdb/ld/emulparams/elf64_s390.sh`
Purpose: 64-bit s390 ELF configuration. Key config: sources `plt_unwind.sh` and `sframe-info.sh`, shared/PIE/RELRO scripts, `SEPARATE_GOTPLT=0` unless `RELRO`, `SYMBOL_ABI_ALIGNMENT=2`, native detection, Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: s390 backend plus optional unwind/SFrame CLI support. Risks/study: RELRO directly controls GOTPLT layout generation.

## `sources/binutils-gdb/ld/emulparams/elf64_sparc.sh`
Purpose: 64-bit SPARC ELF baseline. Key config: shared/PIE generation, text start `0x100000`, page sizes, `NOP`, `NO_SMALL_DATA=yes`, native/libpath detection with Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: base for FreeBSD/Solaris variants. Risks/study: host/target matching strips `64` and `v7/v8/v9`, which is subtle native-detection logic.

## `sources/binutils-gdb/ld/emulparams/elf64_sparc_fbsd.sh`
Purpose: FreeBSD 64-bit SPARC wrapper. Key config: sources `elf64_sparc.sh` and `elf_fbsd.sh`, changes output format to FreeBSD name. Dependencies/integration: thin wrapper. Risks/study: mostly inherited.

## `sources/binutils-gdb/ld/emulparams/elf64_sparc_sol2.sh`
Purpose: Solaris 64-bit SPARC wrapper. Key config: sources SPARC base and `solaris2.sh`, sets 64-bit text start, `EXTRA_EM_FILE=solaris2`, Solaris output format, `LIBPATH_SUFFIX=/sparcv9`, `LIBPATH_SKIP_NONNATIVE=yes`, interpreter `/usr/lib/sparcv9/ld.so.1`. Dependencies/integration: Solaris multilib/userland variant. Risks/study: library suffix here is a path component, not just `64`.

## `sources/binutils-gdb/ld/emulparams/elf64alpha.sh`
Purpose: 64-bit Alpha ELF configuration. Key config: shared/PIE generation, duplicate `.plt` behavior, `DATA_PLT` and `TEXT_PLT`, Alpha-specific NOP encoding, `.reginfo`, text start `0x120000000`. Dependencies/integration: base Alpha ELF target. Risks/study: comments note backend “magically” chooses among duplicate PLT sections.

## `sources/binutils-gdb/ld/emulparams/elf64alpha_fbsd.sh`
Purpose: FreeBSD Alpha wrapper. Key config: sources `elf64alpha.sh` and `elf_fbsd.sh`, uses FreeBSD format name. Dependencies/integration: thin wrapper. Risks/study: mostly inherited.

## `sources/binutils-gdb/ld/emulparams/elf64alpha_nbsd.sh`
Purpose: NetBSD Alpha wrapper. Key config: sources `elf64alpha.sh`, changes `ENTRY=__start`. Dependencies/integration: very small ABI tweak. Risks/study: entry symbol only.

## `sources/binutils-gdb/ld/emulparams/elf64bmip-defs.sh`
Purpose: 64-bit big-endian MIPS shared defs. Key config: sources n32 defs, sets common page size, rebuilds initial readonly sections to include `.MIPS.options`. Dependencies/integration: base for 64-bit MIPS variants. Risks/study: keeps most MIPS logic inherited from n32 defs, so the layering is easy to miss.

## `sources/binutils-gdb/ld/emulparams/elf64bmip.sh`
Purpose: 64-bit big-endian MIPS IRIX-style configuration. Key config: sets 64-bit formats, shared-text start, IRIX `__elf_header`/`__program_header_table`, writable rodata, `EXTRA_EM_FILE=irix`. Dependencies/integration: 64-bit analog of `elf32bmipn32.sh`. Risks/study: rodata writability is again an IRIX compatibility decision.

## `sources/binutils-gdb/ld/emulparams/elf64bpf.sh`
Purpose: eBPF 64-bit ELF configuration. Key config: selects BPF LE default, BE/LE format strings, page size, arbitrary text start `0x00400000`, `EMBEDDED=yes`. Dependencies/integration: minimalist BPF linker script settings. Risks/study: comment notes text start is arbitrary for now.

## `sources/binutils-gdb/ld/emulparams/elf64briscv.sh`
Purpose: Big-endian RV64 wrapper. Key config: sources `elf64lriscv.sh`, sets big-endian output. Dependencies/integration: endian specialization. Risks/study: all ABI/libpath logic inherited.

## `sources/binutils-gdb/ld/emulparams/elf64briscv_lp64.sh`
Purpose: Big-endian RV64 LP64 wrapper. Key config: sources `elf64lriscv_lp64.sh`, sets big-endian output. Dependencies/integration: endian-specific LP64 ABI. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64briscv_lp64f.sh`
Purpose: Big-endian RV64 LP64F wrapper. Key config: sources `elf64lriscv_lp64f.sh`, sets big-endian output. Dependencies/integration: endian-specific FP ABI. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64btsmip.sh`
Purpose: Traditional 64-bit big-endian MIPS variant. Key config: sources 64-bit defs, switches to traditional format names, adds mips16 and gptab sections, sets `TEXT_START_ADDR="0x120000000"`. Dependencies/integration: trad-ABI MIPS64 specialization. Risks/study: less IRIX-specific than `elf64bmip.sh`.

## `sources/binutils-gdb/ld/emulparams/elf64btsmip_fbsd.sh`
Purpose: FreeBSD traditional 64-bit big-endian MIPS wrapper. Key config: sources `elf64btsmip.sh` and `elf_fbsd.sh`, changes format names. Dependencies/integration: adds FreeBSD interpreter path over trad MIPS64. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64hppa.sh`
Purpose: 64-bit HPPA ELF configuration. Key config: fixed HP-UX-like text/data/shared addresses, custom `LIB_PATH`, `ENTRY="main"`, many PA-RISC-specific sections (`.PARISC.*`, `.opd`, `.dlt`, special init/fini/preinit arrays), huge bss sections, TLS placeholder symbols, and reloc sections for `.dlt`/`.opd`. Dependencies/integration: rich HPPA64 script logic with `EXTRA_EM_FILE=hppa64elf`. Risks/study: this file encodes many HP-specific ABI quirks; `.dlt` replaces normal GOT terminology.

## `sources/binutils-gdb/ld/emulparams/elf64kvx.sh`
Purpose: 64-bit KVX ELF embedded configuration. Key config: `ARCH=kvx`, bundle-NOP, 64-bit ELF, `NO_REL_RELOCS=yes`, `EXTRA_EM_FILE=kvxelf`, `EMBEDDED=yes`, no small data, shared-script generation. Dependencies/integration: embedded 64-bit KVX target. Risks/study: very similar to 32-bit KVX with ELFSIZE/embeddedness differences.

## `sources/binutils-gdb/ld/emulparams/elf64kvx_linux.sh`
Purpose: 64-bit KVX Linux ELF configuration. Key config: same base layout as KVX64 but no `EMBEDDED=yes`, enables PIE generation, text starts at first user page `0x10000`. Dependencies/integration: Linux userland counterpart. Risks/study: embedded-mode omission is the main behavioral change.

## `sources/binutils-gdb/ld/emulparams/elf64loongarch-defs.sh`
Purpose: Shared 64-bit LoongArch ELF definitions. Key config: `ARCH=loongarch`, `ELFSIZE=64`, native detection, shared/PIE for non-`*-elf`, fixed LoongArch NOP, text/page sizes, `DATA_GOT=" "`, `SEPARATE_GOTPLT=16`, `.interp` injection. Dependencies/integration: base for LoongArch64. Risks/study: comments note NOP is always encoded big-endian numerically.

## `sources/binutils-gdb/ld/emulparams/elf64loongarch.sh`
Purpose: 64-bit LoongArch wrapper. Key config: sources defs and `dt-relr.sh`, sets `OUTPUT_FORMAT="elf64-loongarch"`, and Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: main LoongArch64 Linux-capable entry, with DT_RELR support enabled explicitly. Risks/study: unlike 32-bit LoongArch defs, DT_RELR is added here.

## `sources/binutils-gdb/ld/emulparams/elf64lppc.sh`
Purpose: Little-endian PPC64 wrapper. Key config: sources `elf64ppc.sh`, sets LE output format. Dependencies/integration: LE specialization of PPC64 ELF. Risks/study: everything else inherited.

## `sources/binutils-gdb/ld/emulparams/elf64lppc_fbsd.sh`
Purpose: FreeBSD little-endian PPC64 wrapper. Key config: sources `elf64lppc.sh` and `elf_fbsd.sh`, sets FreeBSD format and `DEFAULT_PLT_STATIC_CHAIN=1`. Dependencies/integration: FreeBSD-specific PPC64 LE ABI tweak. Risks/study: `DEFAULT_PLT_STATIC_CHAIN` is a notable platform policy change.

## `sources/binutils-gdb/ld/emulparams/elf64lriscv-defs.sh`
Purpose: Shared RV64 definitions layered on RV32 defs. Key config: sources RV32 defs, sets `ELFSIZE=64` and `SEPARATE_GOTPLT=16`. Dependencies/integration: inherits most RISC-V script logic from the 32-bit base. Risks/study: layering means RV64 GP/data logic is still the RV32 implementation unless explicitly overridden.

## `sources/binutils-gdb/ld/emulparams/elf64lriscv.sh`
Purpose: RV64 LP64D default wrapper. Key config: sources RV64 defs, little-endian output, Linux `LIBPATH_SUFFIX="64/lp64d 64"`. Dependencies/integration: default RV64 Linux ABI pathing. Risks/study: comment notes backward-compatible emulation naming.

## `sources/binutils-gdb/ld/emulparams/elf64lriscv_lp64.sh`
Purpose: RV64 LP64 wrapper. Key config: same output, Linux `LIBPATH_SUFFIX="64/lp64 64"`. Dependencies/integration: integer-only ABI library search policy. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64lriscv_lp64f.sh`
Purpose: RV64 LP64F wrapper. Key config: same output, Linux `LIBPATH_SUFFIX="64/lp64f 64"`. Dependencies/integration: floating-point ABI library path selection. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64ltsmip.sh`
Purpose: Traditional little-endian MIPS64 wrapper. Key config: sources `elf64btsmip.sh`, flips output formats to little-endian. Dependencies/integration: LE trad MIPS64 specialization. Risks/study: inherited behavior dominates.

## `sources/binutils-gdb/ld/emulparams/elf64ltsmip_fbsd.sh`
Purpose: FreeBSD traditional little-endian MIPS64 wrapper. Key config: sources `elf64ltsmip.sh` and `elf_fbsd.sh`, swaps format names. Dependencies/integration: FreeBSD plus trad LE MIPS64. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf64mmix.sh`
Purpose: MMIX ELF configuration with special startup semantics. Key config: zero/default text/data starts from magic symbols, `ENTRY=_start.`, custom `OTHER_TEXT_SECTIONS` to synthesize `_start.` and `Main`, `.MMIX.reg_contents`, stack-start symbol, and `EXTRA_EM_FILE=mmixelf`. Dependencies/integration: nonstandard symbol-generation logic in script, not backend-only. Risks/study: comments document a linker `PROVIDE/DEFINED` quirk; startup symbol mediation is subtle.

## `sources/binutils-gdb/ld/emulparams/elf64ppc.sh`
Purpose: PPC64 ELF configuration. Key config: sources PPC common, `plt_unwind`, and `dt-relr`, sets PPC64 arch, unsets many PPC32 small-data defaults, defines TOC/GOT layout, `.rela.opd`/`.rela.toc*`/`.rela.branch_lt`, complex `.branch_lt` alignment expression, `.opd`, `.toc1`, and places `.got/.toc/.plt` before data. Dependencies/integration: main PPC64 script-policy file. Risks/study: TOC/branch_lt layout math is intricate and backend-coupled; this is one of the more complex emulparams files.

## `sources/binutils-gdb/ld/emulparams/elf64ppc_fbsd.sh`
Purpose: FreeBSD PPC64 wrapper. Key config: sources `elf64ppc.sh` and `elf_fbsd.sh`, sets FreeBSD output and `DEFAULT_PLT_STATIC_CHAIN=1`. Dependencies/integration: FreeBSD ABI tweak over PPC64 base. Risks/study: same static-chain note as LE FreeBSD PPC64.

## `sources/binutils-gdb/ld/emulparams/elf64rdos.sh`
Purpose: RDOS x86-64 ELF configuration. Key config: sources `plt_unwind`, 64-bit x86-64 ELF, fixed max/common page size 0x1000, unusual high text and large-data addresses, shared/PIE generation, large sections, native detection. Dependencies/integration: x86-64 backend with RDOS address-space policy. Risks/study: address choices are highly platform-specific and unlike Linux.

## `sources/binutils-gdb/ld/emulparams/elf64tilegx.sh`
Purpose: 64-bit TILE-Gx ELF configuration. Key config: shared/PIE/combreloc, 64-byte alignment, `SEPARATE_GOTPLT=16`, fixed interrupt vectors in high canonical address space. Dependencies/integration: 64-bit counterpart to TILE-Gx 32-bit config. Risks/study: interrupt vector VMAs are sign-extended 64-bit constants.

## `sources/binutils-gdb/ld/emulparams/elf64tilegx_be.sh`
Purpose: Big-endian TILE-Gx 64-bit wrapper. Key config: sources `elf64tilegx.sh`, sets BE output. Dependencies/integration: endian specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf_fbsd.sh`
Purpose: Shared FreeBSD ELF fragment. Key config: sets `ELF_INTERPRETER_NAME="/usr/libexec/ld-elf.so.1"`. Dependencies/integration: sourced by many FreeBSD emulations. Risks/study: tiny but ABI-critical.

## `sources/binutils-gdb/ld/emulparams/elf_haiku.sh`
Purpose: Shared Haiku ELF fragment. Key config: sets `ELF_INTERPRETER_NAME="/system/runtime_loader"`. Dependencies/integration: sourced by Haiku emulations. Risks/study: likewise tiny but runtime-critical.

## `sources/binutils-gdb/ld/emulparams/elf_i386.sh`
Purpose: Main i386 ELF/Linux-style configuration. Key config: sources many x86 option fragments, sets `OUTPUT_FORMAT="elf32-i386"`, shared/PIE, `SEPARATE_GOTPLT=12`, `.plt.got/.plt.sec`, `.rel.tls`, `ALL_TEXT_AFTER_RO`, and Linux/FreeBSD 32-bit library suffix rules. Dependencies/integration: primary 32-bit x86 ELF emulation with generated CLI feature support. Risks/study: multilib policy includes both Linux and FreeBSD cases.

## `sources/binutils-gdb/ld/emulparams/elf_i386_be.sh`
Purpose: Big-endian-addressed i386 ELF variant. Key config: sources protected-data/weak/call-nop fragments, text start `0x80000000`, shared-script generation, `ALL_TEXT_AFTER_RO`, `EXTRA_EM_FILE="elf-x86"`. Dependencies/integration: niche x86 variant lacking some fragments present in normal i386/x86-64. Risks/study: `EXTRA_EM_FILE` is assigned twice redundantly.

## `sources/binutils-gdb/ld/emulparams/elf_i386_fbsd.sh`
Purpose: FreeBSD i386 ELF wrapper. Key config: sources `elf_i386.sh` and `elf_fbsd.sh`, uses `EXTRA_EM_FILE="elf-x86"` and FreeBSD output format. Dependencies/integration: FreeBSD i386 userland. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf_i386_haiku.sh`
Purpose: Haiku i386 ELF wrapper. Key config: sources `elf_i386.sh` and `elf_haiku.sh`, sets text/nonpaged text start `0x200000`, `MAXPAGESIZE=0x1000`, `NOP=0x90909090`, output format unchanged. Dependencies/integration: Haiku userland adjustments. Risks/study: explicit NOP pattern set here, not in base.

## `sources/binutils-gdb/ld/emulparams/elf_i386_sol2.sh`
Purpose: Solaris i386 ELF wrapper. Key config: sources `elf_i386.sh` and `solaris2.sh`, `EXTRA_EM_FILE="solaris2-x86"`, Solaris output format, interpreter `/usr/lib/ld.so.1`. Dependencies/integration: Solaris ABI symbols and loader path. Risks/study: thin but ABI-critical.

## `sources/binutils-gdb/ld/emulparams/elf_i386_vxworks.sh`
Purpose: VxWorks i386 ELF configuration. Key config: standalone x86 ELF-like setup with shared/PIE, then sources `vxworks.sh` and a few x86 option fragments. Dependencies/integration: VxWorks-specific init/fini/TLS behavior plus some x86 CLI options, but fewer than Linux i386. Risks/study: fragment sourcing order differs from normal i386 config.

## `sources/binutils-gdb/ld/emulparams/elf_iamcu.sh`
Purpose: Intel MCU ABI ELF configuration. Key config: sources unwind/protected-data/weak/call-nop fragments, uses `OUTPUT_FORMAT="elf32-iamcu"`, shared/PIE, `SEPARATE_GOTPLT=12`, `.plt.got`, `ALL_TEXT_AFTER_RO`, and Linux 32-bit libpath suffix logic. Dependencies/integration: x86-family but with `ARCH=iamcu`. Risks/study: no CET/DT_RELR fragments here, unlike i386/x86-64.

## `sources/binutils-gdb/ld/emulparams/elf_mipsel_haiku.sh`
Purpose: Haiku MIPS little-endian wrapper. Key config: sources `elf32lmip.sh` and `elf_haiku.sh`. Dependencies/integration: adds Haiku interpreter path to LE MIPS base. Risks/study: no direct output override beyond the sourced LE base.

## `sources/binutils-gdb/ld/emulparams/elf_s390.sh`
Purpose: 31-bit s390 ELF configuration. Key config: shared/PIE generation, no small data, `IREL_IN_PLT`, `SYMBOL_ABI_ALIGNMENT=2`, text start `0x00400000`. Dependencies/integration: 32-bit s390 counterpart to `elf64_s390.sh` but without extra fragments. Risks/study: no RELRO-script generation is enabled here.

## `sources/binutils-gdb/ld/emulparams/elf_x86_64.sh`
Purpose: Main x86-64 ELF configuration. Key config: sources unwind/SFrame/protected-data/weak/reloc-overflow/call-nop/CET/x86 ISA/LAM/PLT/static/DT_RELR fragments, sets 64-bit ELF, shared/PIE, large sections, GOT/PLT/TLS sections, native detection, Linux `LIBPATH_SUFFIX=64`. Dependencies/integration: central x86-64 emulation; generated C gets extensive CLI feature support from sourced snippets. Risks/study: many option families are assembled compositionally here, so behavioral surface spans multiple small fragment files.

## `sources/binutils-gdb/ld/emulparams/elf_x86_64_fbsd.sh`
Purpose: FreeBSD x86-64 wrapper. Key config: sources x86-64 base and `elf_fbsd.sh`, uses `EXTRA_EM_FILE="elf-x86-64"` and FreeBSD output format. Dependencies/integration: FreeBSD userland variant. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/elf_x86_64_haiku.sh`
Purpose: Haiku x86-64 wrapper. Key config: sources x86-64 base and `elf_haiku.sh`, sets `EXTRA_EM_FILE="elf-x86-64"`. Dependencies/integration: Haiku runtime loader path plus x86-64 base. Risks/study: no address overrides here.

## `sources/binutils-gdb/ld/emulparams/elf_x86_64_sol2.sh`
Purpose: Solaris x86-64 wrapper. Key config: sources x86-64 base and `solaris2.sh`, `EXTRA_EM_FILE="solaris2-x86-64"`, Solaris output format, `LIBPATH_SUFFIX=/amd64`, skip nonnative libpath, interpreter `/usr/lib/amd64/ld.so.1`. Dependencies/integration: Solaris multilib/userland specialization. Risks/study: path suffix is directory-style rather than numeric.

## `sources/binutils-gdb/ld/emulparams/extern_protected_data.sh`
Purpose: Adds x86 `-z noextern-protected-data`, `-z indirect-extern-access`, and `-z noindirect-extern-access`. Important symbols: parser/help fragments update `link_info.extern_protected_data` and `link_info.indirect_extern_access`. Dependencies/integration: sourced by x86-family emulations. Risks/study: `indirect_extern_access` uses value `2` to encode explicit CLI selection.

## `sources/binutils-gdb/ld/emulparams/h8300elf.sh`
Purpose: H8/300 embedded ELF baseline. Key config: small page sizes, stack address, and tiny data/read-only/bss section definitions at fixed high addresses. Dependencies/integration: base for H8H/H8S/etc. variants. Risks/study: comments warn many siblings source this file; tiny-section placement is architecture-specific.

## `sources/binutils-gdb/ld/emulparams/h8300elf_linux.sh`
Purpose: H8/300 Linux ELF baseline. Key config: same as embedded H8/300 file but Linux output format string. Dependencies/integration: base for H8 Linux subtype wrappers. Risks/study: still includes embedded-like stack/tiny section assumptions.

## `sources/binutils-gdb/ld/emulparams/h8300helf.sh`
Purpose: H8/300H embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300h"` and larger stack address. Dependencies/integration: subtype specialization. Risks/study: stack range reflects widened address space.

## `sources/binutils-gdb/ld/emulparams/h8300helf_linux.sh`
Purpose: H8/300H Linux wrapper. Key config: sources Linux H8 base, sets H8300H arch and stack address. Dependencies/integration: subtype + Linux format. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/h8300hnelf.sh`
Purpose: H8/300HN embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300hn"`. Dependencies/integration: subtype-only specialization. Risks/study: no stack override here.

## `sources/binutils-gdb/ld/emulparams/h8300self.sh`
Purpose: H8/300S embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300s"` and larger stack. Dependencies/integration: subtype specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/h8300self_linux.sh`
Purpose: H8/300S Linux wrapper. Key config: sources Linux H8 base, sets H8S arch and stack. Dependencies/integration: subtype + Linux format. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/h8300snelf.sh`
Purpose: H8/300SN embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300sn"`. Dependencies/integration: subtype-only specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/h8300sxelf.sh`
Purpose: H8SX embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300sx"`, larger stack, and redefines tiny section placement without `${RELOCATING+...}` wrappers. Dependencies/integration: H8SX-specific memory model. Risks/study: tiny-section overrides differ subtly from the base and can affect load vs run addresses.

## `sources/binutils-gdb/ld/emulparams/h8300sxelf_linux.sh`
Purpose: H8SX Linux wrapper. Key config: sources Linux H8 base, sets H8SX arch, larger stack, and same tiny-section overrides as embedded H8SX. Dependencies/integration: subtype + Linux format. Risks/study: thin but memory-layout-significant.

## `sources/binutils-gdb/ld/emulparams/h8300sxnelf.sh`
Purpose: H8SXN embedded wrapper. Key config: sources `h8300elf.sh`, sets `ARCH="h8300:h8300sxn"`. Dependencies/integration: subtype-only specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/hppa64linux.sh`
Purpose: HPPA64 Linux ELF configuration. Key config: 64-bit Linux output, page sizes, conditional `DATA_SEGMENT_*` behavior for `-N`, `DATA_SECTION_ALIGNMENT`, `.PARISC.unwind`, `.opd/.plt/.dlt`, `.hbss`, TLS placeholder symbols, `.rela.dlt/.rela.opd`, and text-dynamic placement. Dependencies/integration: Linux-specific counterpart to generic HPPA64 ELF. Risks/study: `LD_FLAG=N` materially alters segment-alignment logic.

## `sources/binutils-gdb/ld/emulparams/hppaelf.sh`
Purpose: HPPA 32-bit ELF baseline. Key config: script `hppaelf`, text/page sizes, `ARCH=hppa`, NOP, `START="$START$"`, `EXTRA_EM_FILE=hppaelf`. Dependencies/integration: minimal HPPA ELF base. Risks/study: `$START$` placeholder looks template/backend-coupled.

## `sources/binutils-gdb/ld/emulparams/hppalinux.sh`
Purpose: HPPA Linux 32-bit ELF configuration. Key config: 32-bit Linux format, conditional segment-alignment logic for `-N`, `DATA_SECTION_ALIGNMENT`, PA unwind section, `$global$` symbol, shared/PIE generation, `EXTRA_EM_FILE=hppaelf`. Dependencies/integration: primary HPPA Linux userland script policy. Risks/study: segment-alignment expressions mirror hppa64linux and are easy to break.

## `sources/binutils-gdb/ld/emulparams/hppanbsd.sh`
Purpose: HPPA NetBSD wrapper. Key config: sources `hppalinux.sh`, sets `OUTPUT_FORMAT="elf32-hppa-netbsd"`. Dependencies/integration: NetBSD format naming over Linux-derived base. Risks/study: most behavior is inherited from Linux file.

## `sources/binutils-gdb/ld/emulparams/hppaobsd.sh`
Purpose: OpenBSD HPPA wrapper. Key config: sources `hppanbsd.sh`, changes output format to `elf32-hppa`, lowers text/page sizes to `0x1000`, resets max page size. Dependencies/integration: OpenBSD-specific address/layout tweak over NetBSD-derived base. Risks/study: layering is non-obvious.

## `sources/binutils-gdb/ld/emulparams/i386aout.sh`
Purpose: Generic i386 a.out configuration. Key config: text start `0` or `0x1000` for `-n/-N`, page size `0x1000`, `ARCH=i386`. Dependencies/integration: old a.out path. Risks/study: no ELF/shared features.

## `sources/binutils-gdb/ld/emulparams/i386beos.sh`
Purpose: BeOS PE-style i386 configuration. Key config: `OUTPUT_FORMAT="pei-i386"`, relocatable format `pe-i386`, `TEMPLATE_NAME=beos`. Dependencies/integration: unusual PE-like BeOS target. Risks/study: format/template pairing is distinct from normal PE.

## `sources/binutils-gdb/ld/emulparams/i386bsd.sh`
Purpose: BSD-flavored i386 a.out configuration. Key config: a.out BSD output format, text start switch on `LD_FLAG`, page size `0x1000`. Dependencies/integration: classic BSD toolchain path. Risks/study: simple non-ELF target.

## `sources/binutils-gdb/ld/emulparams/i386go32.sh`
Purpose: GO32/DJGPP-style i386 COFF configuration. Key config: script `i386go32`, output `coff-go32`, text start `0x10a8` or `0` under `-n/-N`, segment size `0x200`. Dependencies/integration: DOS extender format path. Risks/study: non-ELF semantics.

## `sources/binutils-gdb/ld/emulparams/i386lynx.sh`
Purpose: LynxOS i386 ELF configuration. Key config: entry `_main`, static vs dynamic text base selection using `_DYNAMIC`, page size, shared-script generation, interpreter `/usr/lib/ld.so.1`, and unsets `EMBEDDED` to leave room for headers. Dependencies/integration: userland ELF with Lynx-specific entry/layout. Risks/study: `TEXT_START_ADDR` is expression-based and depends on whether `_DYNAMIC` is defined.

## `sources/binutils-gdb/ld/emulparams/i386moss.sh`
Purpose: Moss i386 ELF configuration. Key config: text start `0x2000`, page size constant, `NOP=0x90909090`, shared-script generation, x86 ELF backend. Dependencies/integration: compact userland ELF variant. Risks/study: minimal specialization.

## `sources/binutils-gdb/ld/emulparams/i386msdos.sh`
Purpose: MS-DOS i386 format configuration. Key config: script `i386msdos`, `OUTPUT_FORMAT="msdos"`, segment size `0x10`, `PAD_TEXT=t`. Dependencies/integration: DOS-specific non-ELF output. Risks/study: very different binary model.

## `sources/binutils-gdb/ld/emulparams/i386nto.sh`
Purpose: QNX Neutrino i386 ELF configuration. Key config: text start `0x08048000`, `_btext` symbol for shared links, x86 ELF backend, shared-script generation, NOP `0x9090`. Dependencies/integration: QNX i386 userland. Risks/study: no PIE generation shown here.

## `sources/binutils-gdb/ld/emulparams/i386pe.sh`
Purpose: 32-bit Windows PE configuration. Key config: `OUTPUT_FORMAT="pei-i386"`, relocatable `pe-i386`, PE template, subsystem default, underscore prefix, page size, auto-import enabled. Dependencies/integration: standard PE/COFF i386 target. Risks/study: auto-import behavior is on by default via generated script variant support.

## `sources/binutils-gdb/ld/emulparams/i386pe_posix.sh`
Purpose: PE i386 POSIX-subsystem variant. Key config: same PE setup as `i386pe.sh` but `SUBSYSTEM=7` and `EXECUTABLE_NAME=a.out`. Dependencies/integration: Cygwin-like/posix-on-PE style target. Risks/study: subsystem value is the distinguishing ABI piece.

## `sources/binutils-gdb/ld/emulparams/i386pep.sh`
Purpose: PE+ x86-64 configuration. Key config: `ARCH="i386:x86-64"`, `SCRIPT_NAME=pep`, `OUTPUT_FORMAT="pei-x86-64"`, relocatable `pe-x86-64`, underscore prefix, auto-import. Dependencies/integration: 64-bit Windows PE target. Risks/study: PE+ uses `pep` template, not `pe`.

## `sources/binutils-gdb/ld/emulparams/m32relf.sh`
Purpose: M32R embedded ELF configuration. Key config: text start `0x100`, `ARCH=m32r`, embedded mode, and stack symbol at `0x800000`. Dependencies/integration: base for Linux and little-endian variants. Risks/study: simple target file.

## `sources/binutils-gdb/ld/emulparams/m32relf_linux.sh`
Purpose: M32R Linux ELF configuration. Key config: Linux output format, text start `0x1000`, page size constant, `_stack` symbol via `OTHER_RELOCATING_SECTIONS`, shared/PIE generation. Dependencies/integration: userland counterpart to embedded M32R. Risks/study: no explicit `ENTRY` here.

## `sources/binutils-gdb/ld/emulparams/m32rlelf.sh`
Purpose: Little-endian M32R wrapper. Key config: sources `m32relf.sh`, sets LE output format. Dependencies/integration: endian specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/m32rlelf_linux.sh`
Purpose: Little-endian M32R Linux wrapper. Key config: sources `m32relf_linux.sh`, sets LE Linux format. Dependencies/integration: endian specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/m68hc11elf.sh`
Purpose: M68HC11 embedded board-memory configuration. Key config: ROM/RAM/EEPROM start/sizes, memory-region bindings, `ARCH=m68hc11`, `GENERIC_BOARD=no`, `EXTRA_EM_FILE=m68hc1xelf`. Dependencies/integration: generic ELF template with board-memory model. Risks/study: memory-region names are central to script generation.

## `sources/binutils-gdb/ld/emulparams/m68hc11elfb.sh`
Purpose: M68HC11 generic-board variant. Key config: omits explicit ROM/RAM sizes, keeps memory-region names, `GENERIC_BOARD=yes`. Dependencies/integration: board supplies memory definitions externally. Risks/study: identical output format but different assumption source for memory map.

## `sources/binutils-gdb/ld/emulparams/m68hc12elf.sh`
Purpose: M68HC12 embedded board-memory configuration. Key config: similar to HC11 but with different EEPROM placement/size and `ARCH=m68hc12`. Dependencies/integration: generic memory-region target. Risks/study: device-family memory map differences are encoded here.

## `sources/binutils-gdb/ld/emulparams/m68hc12elfb.sh`
Purpose: M68HC12 generic-board variant. Key config: like HC11 board variant, `GENERIC_BOARD=yes`. Dependencies/integration: external memory-map assumption. Risks/study: thin variant.

## `sources/binutils-gdb/ld/emulparams/m68kelf.sh`
Purpose: M68K ELF userland baseline. Key config: shared/PIE generation, text/page sizes, `NOP=0x4e714e71`, no small data, `EXTRA_EM_FILE=m68kelf`. Dependencies/integration: base for NetBSD wrapper. Risks/study: fairly standard ELF target.

## `sources/binutils-gdb/ld/emulparams/m68kelfnbsd.sh`
Purpose: NetBSD M68K wrapper. Key config: sources `m68kelf.sh`, sets smaller text/page size and clears `MACHINE`. Dependencies/integration: NetBSD userland layout tweak. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/m9s12zelf.sh`
Purpose: S12Z embedded generic-board configuration. Key config: ROM/RAM/EEPROM regions, `ARCH=s12z`, `GENERIC_BOARD=no`, generic template with `genelf`, `NOP=0x00`. Dependencies/integration: board-memory-driven embedded script. Risks/study: uses generic rather than ELF template.

## `sources/binutils-gdb/ld/emulparams/mcorepe.sh`
Purpose: MCore PE configuration. Key config: PE format strings for little/big, `TEMPLATE_NAME=pe`, subsystem default, underscore prefix, page size. Dependencies/integration: Windows-style MCore target. Risks/study: no auto-import here.

## `sources/binutils-gdb/ld/emulparams/mmo.sh`
Purpose: MMIX object format configuration (`mmo`). Key config: `SCRIPT_NAME=mmo`, program/data starts from magic symbols, `OUTPUT_FORMAT=mmo`, relocatable format `elf64-mmix`, `ARCH=mmix`, `EXTRA_EM_FILE=mmo`. Dependencies/integration: non-ELF primary output with ELF as relocatable format. Risks/study: format pairing is unusual.

## `sources/binutils-gdb/ld/emulparams/mn10200.sh`
Purpose: MN10200 embedded ELF configuration. Key config: generic template, text start `0`, page size 1, embedded mode, stack address, COFF-compat ctor/dtor symbols. Dependencies/integration: base for MN10300 wrapper. Risks/study: ctor/dtor names are explicitly legacy-compatibility shims.

## `sources/binutils-gdb/ld/emulparams/mn10300.sh`
Purpose: MN10300 ELF wrapper. Key config: sources `mn10200.sh`, changes output format/arch, uses ELF template, unsets `EXTRA_EM_FILE`, enables shared scripts. Dependencies/integration: more featureful sibling of the embedded MN10200 base. Risks/study: output-format and template switch are significant despite minimal diff.

## `sources/binutils-gdb/ld/emulparams/moxiebox.sh`
Purpose: Little-endian Moxie generic-box configuration. Key config: generic template, LE output format, text start `0x1000`, stack address `0x400000`, embedded mode. Dependencies/integration: contrast with big-endian ELF Moxie target. Risks/study: template/backend differ from `elf32moxie.sh`.

## `sources/binutils-gdb/ld/emulparams/msp430X.sh`
Purpose: MSP430X extended-memory wrapper. Key config: sources `msp430elf.sh`, changes `ARCH=MSP430x43`, ROM/RAM sizes and stack. Dependencies/integration: extended-memory variant over common MSP430 template. Risks/study: architecture string capitalization differs from many other files.

## `sources/binutils-gdb/ld/emulparams/msp430elf.sh`
Purpose: MSP430 ELF baseline. Key config: shell-script shebang, script `elf32msp430`, template `msp430`, generic extra emulation, output format `elf32-msp430`, tiny page size, embedded mode, ROM/RAM sizes, stack. Dependencies/integration: called by extra script generator per comment. Risks/study: unlike many emulparams, it declares itself a standalone shell script.

## `sources/binutils-gdb/ld/emulparams/nds32belf.sh`
Purpose: Big-endian NDS32 wrapper. Key config: sources `nds32elf.sh`, sets `OUTPUT_FORMAT="$BIG_OUTPUT_FORMAT"`. Dependencies/integration: endian-only specialization. Risks/study: base file also sets `COMPILE_IN=no`, which is inherited.

## `sources/binutils-gdb/ld/emulparams/nds32belf16m.sh`
Purpose: Big-endian NDS32 16M wrapper. Key config: sources `nds32elf16m.sh`, sets big-endian output. Dependencies/integration: endian specialization of reduced-memory NDS32 config. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/nds32belf_linux.sh`
Purpose: Big-endian NDS32 Linux wrapper. Key config: sources `nds32elf_linux.sh`, sets big-endian output. Dependencies/integration: endian specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/nds32elf.sh`
Purpose: NDS32 embedded ELF configuration. Key config: text start `0x500000`, `_stack` symbol, ELF script/template, extra emulation `nds32elf`, BE/LE format names, page sizes `0x20`, `EMBEDDED=yes`, `COMPILE_IN=no`. Dependencies/integration: uses external linker script files rather than compiled-in ones. Risks/study: `COMPILE_IN=no` is a notable divergence from normal emulations.

## `sources/binutils-gdb/ld/emulparams/nds32elf16m.sh`
Purpose: NDS32 embedded 16M-memory configuration. Key config: same as `nds32elf.sh` but smaller text start and stack. Dependencies/integration: external-script-based NDS32 variant. Risks/study: thin address-profile variant.

## `sources/binutils-gdb/ld/emulparams/nds32elf_linux.sh`
Purpose: NDS32 Linux configuration. Key config: default-text/stack override variables, Linux format names, `LIB_PATH`, computed text/stack addresses, page size constants, shared/PIE generation, `COMPILE_IN=no`. Dependencies/integration: Linux userland NDS32 with external script files. Risks/study: stack/text defaults are shell-variable-overridable, which is unusual.

## `sources/binutils-gdb/ld/emulparams/ns32knbsd.sh`
Purpose: NetBSD ns32k a.out configuration. Key config: text start `0x1020` or `0x1000`, output `a.out-ns32k-netbsd`, page size, `__DYNAMIC = 0`, `EXTRA_EM_FILE=netbsd`. Dependencies/integration: classic a.out target. Risks/study: executable symbol forces nonshared semantics.

## `sources/binutils-gdb/ld/emulparams/pc532macha.sh`
Purpose: PC532 Mach a.out configuration. Key config: output `a.out-pc532-mach`, page size `0x1000`, text start `0x10020` or `0x10000`, `ARCH=ns32k`. Dependencies/integration: old Mach/a.out path. Risks/study: straightforward non-ELF file.

## `sources/binutils-gdb/ld/emulparams/pdp11.sh`
Purpose: PDP-11 a.out configuration. Key config: script `pdp11`, page size `8192`, `EXTRA_EM_FILE=pdp11`, `DATA_SEG_ADDR` depends on `LD_FLAG` containing `textonly`. Dependencies/integration: classic PDP-11 target. Risks/study: `LD_FLAG` substring matching controls data placement.

## `sources/binutils-gdb/ld/emulparams/pjelf.sh`
Purpose: PJ generic ELF configuration. Key config: generic template, text start `0x1000000`, page size constant, `ARCH=pj`, `NO_REL_RELOCS=yes`. Dependencies/integration: simple ELF target. Risks/study: no extra emulation beyond `genelf`.

## `sources/binutils-gdb/ld/emulparams/pjlelf.sh`
Purpose: Little-endian PJ wrapper. Key config: sources `pjelf.sh`, sets `OUTPUT_FORMAT="elf32-pjl"`. Dependencies/integration: endian specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/plt_unwind.sh`
Purpose: Adds long options for ld-generated unwind info around PLT stubs. Important symbols: `PLT_UNWIND=yes`, `PARSE_AND_LIST_LONGOPTS`, and parser cases toggling `link_info.no_ld_generated_unwind_info`. Dependencies/integration: sourced by emulations that support synthetic unwind info. Risks/study: flips a negative flag (`no_ld_generated_unwind_info`), so semantic polarity is easy to misread.

## `sources/binutils-gdb/ld/emulparams/ppcmacos.sh`
Purpose: Powermac XCOFF configuration. Key config: `TEMPLATE_NAME=aix`, `SCRIPT_NAME=aix`, `OUTPUT_FORMAT="xcoff-powermac"` for both 32/64-bit, `ARCH=powerpc`. Dependencies/integration: AIX-style template used for classic Mac OS XCOFF. Risks/study: non-ELF/XCOFF path.

## `sources/binutils-gdb/ld/emulparams/pruelf.sh`
Purpose: PRU ELF configuration. Key config: `SCRIPT_NAME=pru`, `OUTPUT_FORMAT="elf32-pru"`, common/max page sizes, embedded mode, fixed text/data origins and lengths, `ENTRY=_start`, `EXTRA_EM_FILE=pruelf`. Dependencies/integration: memory-map-driven embedded target. Risks/study: `SCRIPT_NAME` is assigned twice, ending as `pru`.

## `sources/binutils-gdb/ld/emulparams/reloc_overflow.sh`
Purpose: Adds `-z noreloc-overflow` CLI option. Important symbols: help/parser fragments setting `params.no_reloc_overflow_check = true`. Dependencies/integration: sourced by emulations that expose overflow suppression. Risks/study: only a disabling flag is provided here.

## `sources/binutils-gdb/ld/emulparams/score3_elf.sh`
Purpose: SCORE3 ELF configuration. Key config: big-endian default, `GROUP` libraries, text/nonpaged/shared text starts, `_gp` computation, bss/data/sdata symbols, simulator stack, shared-script generation. Dependencies/integration: score ELF backend with typical MIPS-like GP handling. Risks/study: library group default is unusual among emulparams files.

## `sources/binutils-gdb/ld/emulparams/score7_elf.sh`
Purpose: SCORE7 wrapper. Key config: sources `score3_elf.sh`, changes `ARCH=score7`. Dependencies/integration: subtype-only specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/sframe-info.sh`
Purpose: Adds `--discard-sframe` long option and marks `SFRAME_INFO=yes`. Important symbols: parser/help fragments setting `link_info.discard_sframe`. Dependencies/integration: sourced by emulations exposing SFrame section handling. Risks/study: this is long-option based, unlike many `-z` fragments.

## `sources/binutils-gdb/ld/emulparams/sh.sh`
Purpose: SH COFF baseline. Key config: `SCRIPT_NAME=sh`, `OUTPUT_FORMAT="coff-sh"`, text start `0x8000`, page size 128, `ARCH=sh`. Dependencies/integration: base for `shl.sh`. Risks/study: non-ELF path.

## `sources/binutils-gdb/ld/emulparams/shelf.sh`
Purpose: SH ELF embedded baseline. Key config: text start `0x1000`, page size 128, shared scripts, entry `start`, legacy ctor/dtor symbols, stack expression/sentinel with shared-library suppression. Dependencies/integration: base for many SH ELF variants. Risks/study: comment warns sourced by siblings; ctor/dtor names are COFF-compat shims.

## `sources/binutils-gdb/ld/emulparams/shelf_fd.sh`
Purpose: Big-endian SH FDPIC wrapper alias. Key config: sources `shlelf_fd.sh`, sets output format `elf32-shbig-fdpic`. Dependencies/integration: output-selection shim. Risks/study: main FDPIC logic is in the sourced file.

## `sources/binutils-gdb/ld/emulparams/shelf_linux.sh`
Purpose: Big-endian SH Linux wrapper alias. Key config: sources `shlelf_linux.sh`, sets output `elf32-shbig-linux`. Dependencies/integration: endian selection over Linux SH base. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shelf_nbsd.sh`
Purpose: SH NetBSD ELF configuration. Key config: sources `shelf.sh`, sets NetBSD format, text start `0x400000`, page size constant, data-start symbol, entry `_start`, and unsets embedded/stack. Dependencies/integration: userland SH variant. Risks/study: comment typo aside, it is a standard wrapper.

## `sources/binutils-gdb/ld/emulparams/shelf_nto.sh`
Purpose: SH QNX ELF configuration. Key config: text start `0x08040000`, shared scripts, `_btext` symbol for shared links, entry `_start`. Dependencies/integration: QNX variant without embedded assumptions. Risks/study: standalone rather than wrapper over `shelf.sh`.

## `sources/binutils-gdb/ld/emulparams/shelf_uclinux.sh`
Purpose: SH uClinux wrapper. Key config: sources `shelf.sh`, unsets `STACK_ADDR` to suppress `.stack`. Dependencies/integration: minor no-MMU specialization. Risks/study: very thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shelf_vxworks.sh`
Purpose: SH VxWorks baseline. Key config: BE/LE VxWorks output names, shared scripts, entry `__start`, `SYMPREFIX=_`, custom GOT definition with `__GLOBAL_OFFSET_TABLE_`, then `vxworks.sh`. Dependencies/integration: base for `shlelf_vxworks.sh`. Risks/study: VxWorks GOT differs from normal SH ELF.

## `sources/binutils-gdb/ld/emulparams/shl.sh`
Purpose: Little-endian SH COFF wrapper. Key config: sources `sh.sh`, sets `OUTPUT_FORMAT="coff-shl"`. Dependencies/integration: endian specialization for COFF SH. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shlelf.sh`
Purpose: Little-endian SH ELF wrapper. Key config: sources `shelf.sh`, sets `OUTPUT_FORMAT="elf32-shl"`. Dependencies/integration: LE specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shlelf_fd.sh`
Purpose: SH FDPIC ELF configuration. Key config: sources `shlelf_linux.sh`, switches output to `elf32-sh-fdpic`, custom GOT with function descriptors, `.rela.got.funcdesc`, and `.rofixup` begin/end symbols. Dependencies/integration: FDPIC ABI overlay on SH Linux base. Risks/study: comment warns sibling sourcing; GOT semantics materially differ.

## `sources/binutils-gdb/ld/emulparams/shlelf_linux.sh`
Purpose: SH Linux ELF baseline. Key config: Linux format, page sizes, shared/PIE generation, `__data_start`, `.note.ABI-tag` readwrite section. Dependencies/integration: base for BE/LE Linux and FDPIC variants. Risks/study: fairly lean baseline.

## `sources/binutils-gdb/ld/emulparams/shlelf_nbsd.sh`
Purpose: Little-endian SH NetBSD wrapper. Key config: sources `shelf_nbsd.sh`, sets `OUTPUT_FORMAT="elf32-shl-nbsd"`. Dependencies/integration: LE NetBSD SH. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shlelf_nto.sh`
Purpose: Little-endian SH QNX ELF configuration. Key config: same as `shelf_nto.sh` but LE output `elf32-shl`. Dependencies/integration: standalone LE QNX variant. Risks/study: duplicates the BE file instead of sourcing it.

## `sources/binutils-gdb/ld/emulparams/shlelf_vxworks.sh`
Purpose: Little-endian SH VxWorks wrapper. Key config: sources `shelf_vxworks.sh`, sets output to `$LITTLE_OUTPUT_FORMAT`. Dependencies/integration: LE VxWorks specialization. Risks/study: thin wrapper.

## `sources/binutils-gdb/ld/emulparams/shpe.sh`
Purpose: SH PE configuration. Key config: PE format `pei-shl`, template `pe`, subsystem default, underscore prefix, page size. Dependencies/integration: Windows-style SH target. Risks/study: output is explicitly little-endian.

## `sources/binutils-gdb/ld/emulparams/solaris2.sh`
Purpose: Shared Solaris 2 ELF fragment. Key config: `_START_` and `_END_` local symbols, `GENERATE_PIE_SCRIPT=yes`. Dependencies/integration: sourced by Solaris x86/SPARC variants. Risks/study: tiny but ABI-mandated symbol behavior.

## `sources/binutils-gdb/ld/emulparams/static.sh`
Purpose: Injects parsing around dynamic-linker and `-static` handling. Important symbols: extends `PARSE_AND_LIST_ARGS_CASES`; marks `params.has_dynamic_linker` and `params.static_before_all_inputs`. Dependencies/integration: sourced by some x86 emulations to preserve CLI ordering semantics. Risks/study: logic depends on `lang_has_input_file` state external to this fragment.

## `sources/binutils-gdb/ld/emulparams/tic30coff.sh`
Purpose: TI C30 COFF configuration. Key config: `OUTPUT_FORMAT="coff-tic30"`, `OUTPUT_ARCH="tms320c30"`, zero text start, page size 128, `BIG=1`. Dependencies/integration: COFF template path. Risks/study: non-ELF target.

## `sources/binutils-gdb/ld/emulparams/tic3xcoff.sh`
Purpose: TI C3x COFF configuration using TIC4x template family. Key config: `SCRIPT_NAME=tic4xcoff`, `OUTPUT_FORMAT="coff2-tic4x"`, `OUTPUT_ARCH="tic3x"`, `TEMPLATE_NAME=ticoff`, `OUTPUT_FORMAT_TEMPLATE=tic4x`. Dependencies/integration: cross-family template reuse. Risks/study: naming mismatch is intentional and non-obvious.

## `sources/binutils-gdb/ld/emulparams/tic3xcoff_onchip.sh`
Purpose: On-chip-memory TI C3x COFF variant. Key config: same as `tic3xcoff.sh` plus `ONCHIP=yes`. Dependencies/integration: template likely branches on `ONCHIP`. Risks/study: single-flag variant with potentially large layout effect.

## `sources/binutils-gdb/ld/emulparams/tic4xcoff.sh`
Purpose: TI C4x COFF configuration. Key config: `OUTPUT_ARCH="tic4x"`, same `ticoff` template family. Dependencies/integration: standard TI COFF target. Risks/study: minimal file.

## `sources/binutils-gdb/ld/emulparams/tic54xcoff.sh`
Purpose: TI C54x COFF configuration. Key config: output `coff1-c54x`, `ENTRY=_c_int00`, text start `0x0080`, page size `0x1000`, `TEMPLATE_NAME=ticoff`, `OUTPUT_FORMAT_TEMPLATE=tic54x`. Dependencies/integration: TI DSP COFF target. Risks/study: entry symbol is DSP-runtime specific.

## `sources/binutils-gdb/ld/emulparams/v850.sh`
Purpose: V850 embedded ELF configuration. Key config: `EXTRA_EM_FILE=v850elf`, output `elf32-v850`, text/data small-area start addresses, `CALL_TABLE_START_ADDR`, `ENTRY=_start`, embedded mode. Dependencies/integration: specialized V850 memory-model script. Risks/study: multiple small-data region starts are ABI-defining.

## `sources/binutils-gdb/ld/emulparams/v850_rh850.sh`
Purpose: RH850 embedded ELF configuration. Key config: same as `v850.sh` but output `elf32-v850-rh850` and `ARCH=v850_rh850`. Dependencies/integration: RH850 subtype variant. Risks/study: thin but format/arch strings matter.

## `sources/binutils-gdb/ld/emulparams/vanilla.sh`
Purpose: Generic fallback linker-script configuration. Key config: `SCRIPT_NAME=vanilla`, zero text start, page size 128, `ARCH=unknown`, `TEMPLATE_NAME=vanilla`. Dependencies/integration: likely used for minimal/default emulations. Risks/study: no format specified here, so template behavior must be special.

## `sources/binutils-gdb/ld/emulparams/vaxnbsd.sh`
Purpose: NetBSD VAX a.out configuration. Key config: text start `0x1020`, output `a.out-vax-netbsd`, page size `0x1000`, `__DYNAMIC = 0`. Dependencies/integration: classic a.out path. Risks/study: non-ELF target.

## `sources/binutils-gdb/ld/emulparams/vxworks.sh`
Purpose: Shared VxWorks fragment injecting Diab-style init/fini ordering, TLS data/vars sections and symbols, runtime base handling, `_ehdr`/`_edata` symbols, and switching `EXTRA_EM_FILE` to `vxworks`. Dependencies/integration: sourced by many VxWorks emulations to alter both script sections and emulation backend choice. Risks/study: this fragment is high-impact; it unsets `EMBEDDED` and captures previous `EXTRA_EM_FILE` in `VXWORKS_BASE_EM_FILE`.

## `sources/binutils-gdb/ld/emulparams/x86-64-lam.sh`
Purpose: Adds x86-64 LAM-related `-z` options and report modes. Important symbols: parser/help fragments for `lam-u48`, `lam-u57`, and combined `lam-report`, updating `params.lam_u48`, `params.lam_u57`, and report fields. Dependencies/integration: sourced only by x86-64 emulations. Risks/study: report options can set both report flags at once.

## `sources/binutils-gdb/ld/emulparams/x86-64-level-report.sh`
Purpose: Adds `-z isa-level-report=` option for x86-64. Important symbols: parser/help fragments setting `params.isa_level_report` to none/all/needed/used. Dependencies/integration: paired with `x86-64-level.sh` in x86 emulations. Risks/study: `all` is implemented as a bitwise OR of needed and used.

## `sources/binutils-gdb/ld/emulparams/x86-64-level.sh`
Purpose: Adds `-z x86-64-baseline` and `-z x86-64-v[234]` options. Important symbols: parser/help fragments setting `params.isa_level`, with validation via `strtoul`. Dependencies/integration: x86-family generated emulation code. Risks/study: invalid levels fatal-error immediately.

## `sources/binutils-gdb/ld/emulparams/x86-64-plt.sh`
Purpose: Adds `-z mark-plt` / `-z nomark-plt` option support, with help text dependent on compile-time default `DEFAULT_LD_Z_MARK_PLT`. Dependencies/integration: sourced by x86-64/x32 emulations. Risks/study: help text polarity changes based on configured default, not runtime state.

## `sources/binutils-gdb/ld/emulparams/x86-report-relative.sh`
Purpose: Adds `-z report-relative-reloc` CLI support. Important symbols: parser/help fragments setting `params.report_relative_reloc = 1`. Dependencies/integration: x86-family option fragment. Risks/study: one-way enable-only flag here.

## `sources/binutils-gdb/ld/emulparams/xgateelf.sh`
Purpose: XGATE embedded generic-board configuration. Key config: ROM/RAM/EEPROM region starts/sizes, generic template with `genelf`, `ARCH=xgate`, `GENERIC_BOARD=no`. Dependencies/integration: board-memory-driven target. Risks/study: same style as HC11/HC12/S12Z family files.

## `sources/binutils-gdb/ld/emulparams/z80.sh`
Purpose: Z80 COFF configuration. Key config: script/output arch, `OUTPUT_FORMAT="coff-z80"`, `TEXT_START_ADDR=0x100`, `EXTRA_EM_FILE=z80`. Dependencies/integration: non-ELF Z80 target. Risks/study: contrasts with `elf32z80.sh`.

## `sources/binutils-gdb/ld/emulparams/z8001.sh`
Purpose: Z8001 COFF configuration. Key config: `SCRIPT_NAME=z8000`, `OUTPUT_FORMAT="coff-z8k"`, `OUTPUT_ARCH="z8001"`, page size 128, `BIG=1`. Dependencies/integration: COFF target. Risks/study: big-endian flag explicit.

## `sources/binutils-gdb/ld/emulparams/z8002.sh`
Purpose: Z8002 COFF configuration. Key config: same as Z8001 but `OUTPUT_ARCH="z8002"` and no `BIG=1`. Dependencies/integration: sibling COFF target. Risks/study: architecture string distinguishes segmented vs non-segmented model.

## `sources/binutils-gdb/ld/emultempl/spu_icache.S`
Purpose: Minimal SPU assembly handlers for icache branch/call overlay hooks. Important symbols: `__icache_br_handler`, `__icache_call_handler`, both just `stop`. Dependencies/integration: linked into SPU emulation/runtime support as stubs/placeholders. Risks/study: behavior is intentionally abort-like; real systems may need replacement.

## `sources/binutils-gdb/ld/emultempl/spu_ovl.S`
Purpose: SPU overlay manager in hand-written assembly, handling overlay return, load, DMA transfer, bookkeeping, and optional IRQ save/restore. Important symbols: `__ovly_return`, `__ovly_load`, `__ovly_load_event`, `_ovly_debug_event`, globals like `__ovly_current`, and many register aliases/constants for DMA (`MFC_*`). Dependencies/integration: tightly coupled to SPU hardware channels, `_ovly_table`, `_ovly_buf_table`, and linker-generated overlay metadata. Risks/study: highly timing-/layout-sensitive code with compile-time conditionals (`OVLY_IRQ_SAVE`, `OVL_STUB_SIZE`); understanding register conventions and DMA synchronization is essential.

## `sources/binutils-gdb/ld/emultempl/stringify.sed`
Purpose: Sed script that escapes input and emits it as C string literal chunks. Important transforms: escapes quotes/backslashes, appends `\n\`, starts/ends quoted blocks every 25 lines, and fixes the final terminator. Dependencies/integration: likely used when embedding scripts/templates into generated C. Risks/study: chunking every 25 lines avoids overly long source literals; line-number assumptions are hard-coded.

## `sources/binutils-gdb/ld/genscrba.sh`
Purpose: Bash-specific helpers for emulation C generation with accurate `#line` directives. Important symbols: `source_em` tracks `em_script`; `fragment` emits `#line` using `BASH_LINENO` then appends to `e${EMULATION_NAME}.c`. Dependencies/integration: sourced by `genscripts.sh` only when `BASH_LINENO` support is detected. Risks/study: relies on Bash internals (`BASH_VERSINFO`, `BASH_LINENO`), so fallback exists elsewhere.

## `sources/binutils-gdb/ld/genscripts.sh`
Purpose: Central generator for linker scripts (`ldscripts/*.x*`) and emulation C files (`e*.c`). Important flow: parses environment/args, sources `emulparams/${EMULATION_NAME}.sh`, computes native/sysroot-aware `LIB_PATH`, emits many script variants for `-r`, `-Ur`, default, `-n/-N`, `-shared`, `-pie`, `-z separate-code`, `-z relro`, `-z combreloc`, auto-import, and then sources `emultempl/${TEMPLATE_NAME}.em` to generate `e${EMULATION_NAME}.c`. Dependencies/integration: this is the bridge between `emulparams/*`, `scripttempl/*.sc`, `emultempl/*.em`, and make dependency tracking. Risks/study: much ld behavior is baked into generated artifacts here; library-path construction, script-variant flags (`LD_FLAG`, `CREATE_SHLIB`, `RELRO_NOW`, etc.), and `COMPILE_IN` handling are the core study points.

## `sources/binutils-gdb/ld/ld.h`
Purpose: Main public/internal ld header defining common macros, i18n wrappers, CLI/config structures, wildcard/sorting types, linker-phase accounting APIs, and global config declarations. Important symbols: `args_type command_line`, `ld_config_type config`, wildcard structures, `EMULATION_ENVIRON`, `TARGET_ENVIRON`, orphan-handling enum, phase enum/APIs, and `abort()` remapped to `ld_abort`. Dependencies/integration: included widely across ld; depends on libc locale/i18n, BFD scalar types, and backend code that fills/reads `command_line` and `config`. Risks/study: this file is the control-plane schema for linker behavior; many booleans correspond directly to CLI options or script directives, and `abort` macro replacement affects diagnostics.

## `sources/binutils-gdb/ld/ldbuildid.c`
Purpose: Implements build-id style validation, size calculation, and byte generation for `md5`, `sha1`, optional `xx`, `uuid`, and literal hex styles. Important functions: `validate_build_id_style`, `compute_build_id_size`, `generate_build_id`, plus local `read_hex` and `xx_process_bytes`. Dependencies/integration: uses `md5.h`, `sha1.h`, optional inline `xxhash`, `checksum_fn` callback from caller, and Windows UUID APIs under MinGW. Risks/study: style parsing accepts separators in hex IDs; `generate_build_id` assumes prior validation and `abort()`s on impossible cases, so callers must sanitize input first.

## `sources/binutils-gdb/ld/ldbuildid.h`
Purpose: Header for build-id support. Important symbols: `validate_build_id_style`, `compute_build_id_size`, callback typedefs `sum_fn` and `checksum_fn`, and `generate_build_id`. Dependencies/integration: consumed by linker code that wants to compute/build `.note.gnu.build-id` contents. Risks/study: callback-based design means hashing logic is decoupled from how BFD contents are walked.
