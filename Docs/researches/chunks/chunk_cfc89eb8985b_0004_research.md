# Chunk Research: chunk_cfc89eb8985b_0004

Source path: `sources/gcc/gcc/configure`
Line range: 26684-35179

## Scope Overview

This chunk is a late, generated-autoconf section of GCC's `configure` script. It starts at the tail of the previous GNU indirect-function probe, then performs a large sequence of host, target, assembler, linker, C library, language, plugin, PIE, CET, and target ABI feature checks. Most work is done by shell conditionals, `case` dispatch over `target`, `target_os`, `host`, and `cpu_type`, generated `conftest` source/assembly snippets, and Autoconf helper functions such as `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_cpp`, and `ac_fn_cxx_check_func`.

The chunk's main outputs are cache variables (`gcc_cv_*`, `ac_cv_*`), generated preprocessor definitions appended to `confdefs.h`, generated build helper files (`Make-hooks`, `option-includes.mk`, `.gdbinit`, `gcc-driver-name.h`), and make/configuration substitution variables such as `PICFLAG`, `LD_PICFLAG`, `pluginlibs`, `LIBGDIAGNOSTICS`, `LINKER_HASH_STYLE`, `DIAGNOSTICS_*_DEFAULT`, `libgccjit_version`, `CET_HOST_FLAGS`, and language-fragment lists.

The line range ends in the middle of the `s390*-linux*` `--enable-s390-excess-float-precision` autodetection test, so the final result handling for that option is a cross-chunk continuation.

## APIs and Entry Points

This is shell script, so "APIs" are configure options, generated macros, cache variables, and build variables rather than C/C++ functions.

### Linker Version and Visibility

- Parses `$gcc_cv_ld --version` or Solaris `$gcc_cv_ld -V` into `ld_ver`, `ld_vers`, `ld_date`, `ld_vers_major`, `ld_vers_minor`, and `ld_vers_patch`.
- Enforces GNU ld 2.30+ on Solaris targets when GNU ld is used.
- Checks linker `.hidden` support into `gcc_cv_ld_hidden`.
  - In-tree GNU ld is accepted for ELF binutils 2.13+.
  - gold, mold, and wild are assumed to support it.
  - old GNU ld versions and unknown non-GNU targets are rejected except AIX, Darwin, HP-UX, and Solaris cases.
- Combines previous assembler hidden support (`gcc_cv_as_hidden`) with linker support to set `libgcc_visibility=yes` and define `HAVE_GAS_HIDDEN`.
- Checks read-only/read-write section mixing with assembler/linker/objdump test objects and defines `HAVE_LD_RO_RW_SECTION_MIXING` when the resulting section is writable.

### Init/Fini Arrays and Host Aliases

- Handles `--enable-initfini-array`.
  - Native IA-64 runs a program using `.init_array`.
  - Other native ELF targets test linker sorting of `.ctors`, `.dtors`, `.init_array.N`, and `.fini_array.N`, including Solaris assembler/linker syntax variants.
  - A C preprocessor test requires ELF plus glibc 2.4+ or Solaris support.
  - Cross AArch64 Linux is assumed supported; most other cross configurations default to no.
  - Defines `HAVE_INITFINI_ARRAY_SUPPORT` as `1` or `0`.
- Checks host/build C++ support for `__attribute__((alias))` and defines `HAVE_ATTRIBUTE_ALIAS`.

### Generic Assembler Capabilities

- LoongArch-only check for assembler `-mno-relax`, used to disable relaxation during LEB128 probing.
- Checks `.uleb128` and `.sleb128` plus symbol arithmetic by assembling a `.data` sequence and verifying bytes with `objdump`, `otool`, or `readelf`; defines `HAVE_AS_LEB128` to `1` or `0`.
- Defines helper shell function `gcc_fn_eh_frame_ro()` to assemble `conftest.s` with an optional mode flag and inspect `.eh_frame` read-only status.
- Checks CFI support:
  - `.cfi_startproc`, `.cfi_offset`, `.cfi_same_value`, `.cfi_def_cfa`, `.cfi_escape`, `.cfi_endproc`.
  - Solaris additionally verifies `.eh_frame` read/write expectations against `gcc_cv_ld_ro_rw_mix`, `as_32_opt`, and `as_64_opt`.
  - Darwin x86/powerpc disables CFI despite assembler acceptance because of compact-unwind incompatibilities.
  - Defines `HAVE_GAS_CFI_DIRECTIVE`.
- If CFI and objdump are available, checks long CFI advances and defines `HAVE_GAS_CFI_WORKING`.
- Checks `.cfi_personality` and defines `HAVE_GAS_CFI_PERSONALITY_DIRECTIVE`.
- Checks `.cfi_sections .debug_frame`, with PE/COFF relocation validation, and defines `HAVE_GAS_CFI_SECTIONS_DIRECTIVE`.
- Checks old GAS `.eh_frame` optimization bug by comparing expected object dumps; defines `USE_AS_TRADITIONAL_FORMAT` if `--traditional-format` is needed.
- Checks section flags and formats:
  - Exclude flag `"e"` or Solaris `#exclude`, defining `HAVE_GAS_SECTION_EXCLUDE`.
  - `SHF_GNU_RETAIN` `"R"` flag, disabled for Solaris ld, defining `HAVE_GAS_SHF_GNU_RETAIN`.
  - Link-order `"o"` flag, disabled for Solaris ld, defining `HAVE_GAS_SECTION_LINK_ORDER`.
  - Mergeable string sections with `@progbits` or `%progbits`, defining `HAVE_GAS_SHF_MERGE`.
  - COMDAT group syntax for GNU as, `%progbits`, or Solaris `.group`, gated by linker support and `--enable-comdat`, defining `HAVE_COMDAT_GROUP`.
- Checks DWARF line table `.loc ... is_stmt` and `discriminator` support, defining `HAVE_GAS_LOC_STMT` and `HAVE_GAS_DISCRIMINATOR`.
- Captures `--enable-newlib-nano-formatted-io` as a validated yes/no flag for later GCC feature gating.

### TLS Probing

- Builds an architecture-specific TLS assembly snippet in `conftest_s` and optional assembler flags in `tls_as_opt`.
- Covers many targets: Alpha, ARC, CRIS, FR-V, HPPA Linux, ARM, i386/x86_64, IA-64, LoongArch, MicroBlaze, MIPS, m68k, AArch64, OpenRISC, PowerPC AIX/ELF, RISC-V, s390/s390x, SH, SPARC, and Xtensa.
- Honors `--enable-tls`:
  - `no` disables.
  - `yes` forces `HAVE_AS_TLS`.
  - default probes when a target snippet exists.
- For Windows/PE/Cygwin/MinGW targets, validates that linker handling of `@secrel32` relocations is not broken; it errors if support cannot be verified or the linker is known broken.
- Defines `HAVE_AS_TLS` when enabled or detected.

### Target-Specific Linker/Assembler Checks

- Checks linker `-Bstatic`/`-Bdynamic` or target equivalents (`-bstatic`/`-bdynamic` on AIX, `-aarchive_shared`/`-adefault` on HP-UX), defining `HAVE_LD_STATIC_DYNAMIC`, `LD_STATIC_OPTION`, and `LD_DYNAMIC_OPTION`.
- Checks version-script support and records `ld_version_script_option` for JIT makefiles, using `--version-script` for GNU/in-tree ld or `-M` for Solaris.
- Checks linker soname option and records `ld_soname_option` (`-soname`, Darwin `-install_name`, Solaris `-h`) for JIT makefiles.
- Optionally checks GNU ld `--demangle` and defines `HAVE_LD_DEMANGLE`.
- Checks LTO linker plugin support from `liblto_plugin.la`, `ORIGINAL_PLUGIN_LD_FOR_TARGET`, GNU ld/gold versions, and mold. Defines numeric `HAVE_LTO_PLUGIN`:
  - `0` no plugin support.
  - `1` old gold support only when explicitly requested via `-fuse-linker-plugin`.
  - `2` default-capable support.
- Darwin assembler checks for `-mmacosx-version-min` and `.build_version`, defining `HAVE_AS_MMACOSX_VERSION_MIN_OPTION` and `HAVE_AS_MACOS_BUILD_VERSION`.
- CPU/target checks define many target macros, including:
  - AArch64: `HAVE_AS_MABI_OPTION`, `HAVE_AS_SMALL_PIC_RELOCS`, `HAVE_AS_AEABI_BUILD_ATTRIBUTES`, plus validation of branch-protection and Cortex-A53 workaround configure options.
  - Alpha: explicit and `jsrdirect` relocation support.
  - AVR: `--mlink-relax`, `-mrmw`, `-mgcc-isr`, avrxmega `.rodata` in flash, and avrxmega2/4 FLMAP linker support.
  - CRIS: `-no-mul-bug-abort`.
  - SPARC: `-relax`, offsetable `%lo()`, LEON instructions.
  - x86/PE and x86 ELF: Cygwin wrapper capability, `.comm` alignment, `.secrel32`, section alignment, LLVM assembler `x86-pad-for-align`, x87 mnemonics, cmov syntax, `.quad`, `sahf`, movq syntax, HLE prefixes, swap suffix, different-section deltas, rep/lock prefixes, `ud2`, multiple TLS relocations, GOT32X, code-6 GOTTPREL, GOTOFF in data, and `___tls_get_addr` via GOT.
  - IA-64: `ltoffx`/`ldxmov` relocations.
  - PowerPC/AIX/ELF: `.machine`, `mfcr` fields, Power10 HTM, rel16, VSX, `.gnu_attribute`, entry markers, PLT sequence markers, AIX `.ref`, and AIX DWARF location list support.
  - MIPS: pcrel and gp-rel explicit relocs, `-mno-shared`, `.gnu_attribute`, `.module`, `.micromips`, `.dtprelword`, DSPR1, explicit JALR relocation, linker `.eh_frame` personality relaxation, and `-mnan=`.
  - MSP430: `.gnu_attribute` and `.mspabi_attribute`.
  - NDS32: `.attribute`.
  - RISC-V: `-misa-spec=`, several `-march` extension spellings, and B extension support.
  - LoongArch: `.dtprelword`, explicit relocs, call36, EH frame pcrel encoding, `-mrelax`, conditional branch relaxation, TLS LE relaxation, and 16-byte atomics.
  - s390: `.gnu_attribute`, `.machine`/`.machinemode`, architecture modifiers, vector load/store alignment hints, and z13-specific alignment hints.
- Requires GNU assembler for MIPS, LoongArch, and HP-UX unless cross/build conditions make direct verification impossible.
- Requires LLVM assembler version 13.0.1+ for AMD GCN.
- Checks ARM assembler context-specific architecture extensions and defines `HAVE_GAS_ARM_EXTENDED_ARCH`.

### DWARF and Debug Section Checks

- Selects a target-specific `insn` for assembler DWARF tests based on `cpu_type`.
- Checks DWARF2 `.debug_line` emission and a duplicate `.file` bug; defines `HAVE_AS_DWARF2_DEBUG_LINE` only when both pass.
- If LEB128 is supported, checks DWARF2 debug view support and defines `HAVE_AS_DWARF2_DEBUG_VIEW`.
- Checks assembler `--gdwarf2` and `--gdwarf-5` support, defining `HAVE_AS_GDWARF2_DEBUG_FLAG` and `HAVE_AS_GDWARF_5_DEBUG_FLAG`.
- Assembles synthetic compiler-generated DWARF4 `.debug_line` for 64-bit then 32-bit address sizes, verifies `--gdwarf-4`, APP marker handling, and whether `--gdwarf-4`/`--gdwarf-5` works for all sources without causing `conftest.s` to appear as a compile unit. Defines `HAVE_AS_WORKING_DWARF_N_FLAG`.
- Checks assembler `--debug-prefix-map` and defines `HAVE_AS_DEBUG_PREFIX_MAP`.
- Checks assembler compressed debug support:
  - `0` unsupported.
  - `1` zlib supported.
  - `2` zstd also supported.
  - Defines `HAVE_AS_COMPRESS_DEBUG`, `AS_COMPRESS_DEBUG_OPTION`, and `AS_NO_COMPRESS_DEBUG_OPTION`.
- Checks `.lcomm` alignment and defines `HAVE_GAS_LCOMM_WITH_ALIGNMENT`.

### Target C Library and Linker Runtime Features

- Defines `PREFIX_INCLUDE_DIR` for non-system native installs without sysroot.
- Determines target glibc version from `--with-glibc-version` or `$target_header_dir/features.h`, defining `TARGET_GLIBC_MAJOR` and `TARGET_GLIBC_MINOR`.
- Handles `--enable-gnu-unique-object`; when not explicit, requires assembler `gnu_unique_object` plus glibc 2.11+ before defining `HAVE_GAS_GNU_UNIQUE_OBJECT`.
- Checks assembler tolerance for `# 0 ""` line directives and defines `HAVE_AS_LINE_ZERO`.
- Checks thin archive support with GNU ar `rcT`.
- Checks linker support for:
  - `--eh-frame-hdr`, defining `HAVE_LD_EH_FRAME_HDR`.
  - PIE, defining `HAVE_LD_PIE`.
  - PIE copy relocations, defining `HAVE_LD_PIE_COPYRELOC`.
  - EH-compatible `--gc-sections`, defining `HAVE_LD_EH_GC_SECTIONS`.
  - known EH GC bug, defining `HAVE_LD_EH_GC_SECTIONS_BUG`.
  - compressed debug sections, defining `HAVE_LD_COMPRESS_DEBUG` and `LD_COMPRESS_DEBUG_OPTION`.
  - Solaris `-z ctf`, defining `HAVE_LD_CTF`.
  - Darwin ld64 capabilities (`LD64_VERSION`, `LD64_HAS_DEMANGLE`, `LD64_HAS_EXPORT_DYNAMIC`, `LD64_HAS_NO_DEDUPLICATE`, `LD64_HAS_PLATFORM_VERSION`, `LD64_HAS_MACOS_VERSION_MIN`) and dsymutil version macros.
  - PE broken DWARF5 and `--disable-dynamicbase`, defining `HAVE_LD_BROKEN_PE_DWARF5` and `HAVE_LD_PE_DISABLE_DYNAMICBASE`.
  - `--as-needed`/`--no-as-needed`, defining `HAVE_LD_AS_NEEDED`, `LD_AS_NEEDED_OPTION`, `LD_NO_AS_NEEDED_OPTION`, and optionally `USE_LD_AS_NEEDED_LDSCRIPT`.
  - Solaris clearcap mapfiles, defining `HAVE_LD_CLEARCAP`.
  - PowerPC `.gnu.attributes` long-double merging, no-dot-symbols, large TOC, and TOC pointer alignment, defining corresponding macros.
  - `--build-id`, defining `HAVE_LD_BUILDID`; `--enable-linker-build-id` can define `ENABLE_LD_BUILDID`.
  - `--sysroot`, defining `HAVE_LD_SYSROOT`.
- Handles `--enable-libssp` and checks whether target libc provides stack protector support, defining `TARGET_LIBC_PROVIDES_SSP`.
- Handles `--enable-default-ssp`, defining `ENABLE_DEFAULT_SSP` only when target libc support exists and target is not IA-64.
- Defines `TARGET_PROVIDES_LIBATOMIC` if `TARGET_CONFIGDIRS` includes `libatomic`.
- Checks target `<sys/sdt.h>` and defines `HAVE_SYS_SDT_H`.
- Determines default 128-bit long double support for PowerPC, SPARC, s390, and Alpha Linux targets, defining `TARGET_DEFAULT_LONG_DOUBLE_128`.
- Validates `--with-long-double-format` for 64-bit PowerPC VSX Linux only.
- Checks PowerPC glibc 2.23+ HWCAP-in-TCB support and defines `TARGET_LIBC_PROVIDES_HWCAP_IN_TCB`.
- Checks MIPS libc PT_GNU_STACK handling and defines `TARGET_LIBC_GNUSTACK`.
- Checks target `dl_iterate_phdr` support for Solaris, DragonFly/FreeBSD headers, and musl Linux, defining `TARGET_DL_ITERATE_PHDR`.

### Build-System, Language, and Plugin Outputs

- Rejects obsolete `--with-gc`.
- Captures `HOST_LIBS`.
- Handles `--with-system-zlib`, controlling `zlibdir` and `zlibinc`.
- Handles maintainer mode and tool defaults (`MAINT`, `CTAGS`, `ETAGS`, `CSCOPE`).
- Handles deprecated `--enable-link-mutex` and current `--enable-link-serialization`, setting `DO_LINK_MUTEX` and `DO_LINK_SERIALIZATION`.
- Scans `${srcdir}/*/config-lang.in`:
  - Reads `language`, `gcc_subdir`, `compilers`, `outputs`, `gtfiles`, `subdir_requires`.
  - Builds `subdirs`, `all_selected_languages`, `all_lang_configurefrags`, `all_lang_makefrags`, `all_languages`, `all_compilers`, `all_outputs`, `all_gtfiles`, `lang_opt_files`, `lang_specs_files`, and `lang_tree_files`.
  - Defines `ENABLE_LTO` when the selected language set includes LTO.
- Builds `check_languages` and `selftest_languages`.
- Generates `Make-hooks` with per-language target dependencies and optional serialized link ordering.
- Generates `option-includes.mk` from `$srcdir/opt-include.awk` and `$all_opt_files`.
- Generates `.gdbinit`, adding source directories, config output file path directory, language subdirectories, `gdbinit.in`, `gdbhooks`, and ASan helper script when `CFLAGS` includes `-fsanitize=address`.
- Sets `gcc_tooldir`.
- Captures `--enable-version-specific-runtime-libs`.
- Emits user-facing link setup messages for native/cross build combinations.
- Defines `HAVE_isl` when `ISLLIBS` is non-empty.
- Handles `--enable-plugin`:
  - Defaults to enabled except MinGW, where default plugin support is disabled.
  - MinGW explicit plugin support uses import-library/export flags and skips normal checks.
  - Darwin uses `nm -g` or target `nm`; other hosts use `objdump -T`.
  - Checks exported symbols and uses `-rdynamic` if needed.
  - Searches for `dlopen` in default libs and `-ldl`.
  - Tests building a shared object with `-fPIC -shared`, or Darwin `-shared -undefined dynamic_lookup`.
  - Fails explicitly requested plugin builds when required host support is missing.
  - Defines `ENABLE_PLUGIN`.
- Handles `--enable-host-shared`, `--enable-host-pie`, `--enable-libgdiagnostics`, `--enable-host-bind-now`, `--enable-libquadmath-support`, `--with-linker-hash-style`, `--with-diagnostics-color`, and `--with-diagnostics-urls`.
- Generates `gcc-driver-name.h` with `GCC_DRIVER_NAME` from `${target_noncanonical}`, GCC base version, and `exeext`.
- Handles `--enable-versioned-jit`, setting `libgccjit_version`.
- Handles `--enable-default-pie` and defines `ENABLE_DEFAULT_PIE`.
- Checks host compiler/linker flags:
  - `-fno-PIE`, setting `gcc_cv_c_no_fpie`.
  - `-no-pie`, setting `gcc_cv_no_pie`.
  - Computes `PICFLAG` from host shared/PIE/no-PIE policy.
  - Computes `LD_PICFLAG`, appending `-Wl,-z,now` for `--enable-host-bind-now`.
- Handles Intel CET host flags:
  - Validates `--enable-cet=yes|no|auto`.
  - Only considers Linux i386/x86_64 hosts.
  - Checks compiler/assembler `-fcf-protection` and `setssbsy`.
  - Checks link support for `-fcf-protection=none -Wl,-z,ibt,-z,shstk`.
  - On native builds, runs probes for multi-byte NOP support and whether host CET is active; errors if CET is disabled on a CET-enabled host.
  - Sets `CET_HOST_FLAGS=-fcf-protection` only if CET is enabled, then clears it unless selected languages include JIT.
- Checks linker `-z bndplt` and `--push-state`/`--pop-state`, defining `HAVE_LD_BNDPLT_SUPPORT` and `HAVE_LD_PUSHPOPSTATE_SUPPORT`.
- Starts s390 Linux `--enable-s390-excess-float-precision` handling and autodetection of whether target libc `float_t` is clamped to `double`.

## Control Flow

The chunk is a linear configure pipeline with several large `case` dispatches:

1. Finish the prior GNU indirect-function macro emission and establish linker version metadata.
2. Run generic linker/assembler feature probes that affect global code generation and libgcc behavior.
3. Run constructor/destructor array and host compiler alias probes.
4. Run broad assembler syntax and object-format capability checks, mostly producing `HAVE_GAS_*` and `HAVE_AS_*` macros.
5. Build one target-specific TLS assembly test and decide whether TLS support is available or forced.
6. Run target OS and CPU-specific checks through nested `case "$target_os"` and `case "$target"` blocks.
7. Run debug-info, compressed-debug, and `.lcomm` capability checks.
8. Determine target libc capabilities from headers, configured glibc version, direct compile/link checks, and target triples.
9. Configure maintainer/link serialization settings and language hook files.
10. Configure plugin, host shared/PIE, diagnostics, JIT versioning, default PIE, CET, and late linker options.
11. Enter the s390 excess-float-precision autodetection block, which continues beyond this chunk.

Most probes follow the same pattern:

- Respect a cached `gcc_cv_*` or `ac_cv_*` variable when available.
- Initialize the result to `no`, `0`, or `unknown`.
- Check that required tools such as `$gcc_cv_as`, `$gcc_cv_ld`, `$gcc_cv_objdump`, `$gcc_cv_nm`, `$AR`, `$CC`, or `$CXX` are available.
- Write a temporary `conftest` source or assembly file.
- Run the tool under test, logging the command through generated Autoconf `ac_try` scaffolding.
- Inspect exit status, output, object dump, symbol table, or executable behavior.
- Remove temporary files.
- Append preprocessor defines to `confdefs.h` or assign build variables.

Error paths are mostly hard failures through `as_fn_error`, used when an explicit user option cannot be honored, a required target tool is too old, or a target-specific safety check cannot be completed.

## State and Outputs

Important mutable state introduced or changed in this chunk includes:

- Linker metadata: `ld_ver`, `ld_vers`, `ld_date`, `ld_vers_major`, `ld_vers_minor`, `ld_vers_patch`, `ld_is_gold`, `ld_bndplt_support`, `ld_pushpopstate_support`.
- Linker cache/state variables: `gcc_cv_ld_hidden`, `gcc_cv_ld_ro_rw_mix`, `gcc_cv_ld_static_dynamic`, `gcc_cv_ld_version_script`, `gcc_cv_ld_soname`, `gcc_cv_ld_demangle`, `gcc_cv_lto_plugin`, `gcc_cv_ld_eh_frame_hdr`, `gcc_cv_ld_pie`, `gcc_cv_ld_pie_copyreloc`, `gcc_cv_ld_eh_gc_sections`, `gcc_cv_ld_eh_gc_sections_bug`, `gcc_cv_ld_compress_debug`, `gcc_cv_ld_ctf`, `gcc_cv_ld_as_needed`, `gcc_cv_ld_buildid`, `gcc_cv_ld_sysroot`.
- Assembler cache variables: `gcc_cv_as_leb128`, `gcc_cv_as_cfi_*`, `gcc_cv_as_eh_frame`, section flag variables, COMDAT variables, TLS variables, target-specific `gcc_cv_as_*` values, DWARF/debug variables, and compressed-debug variables.
- Target libc/ABI variables: `glibc_version_major`, `glibc_version_minor`, `gcc_cv_libc_provides_ssp`, `gcc_cv_target_ldbl128`, `gcc_cv_libc_provides_hwcap_in_tcb`, `gcc_cv_libc_gnustack`, `gcc_cv_target_dl_iterate_phdr`, and partial `enable_s390_excess_float_precision`.
- Host/build variables: `HOST_LIBS`, `zlibdir`, `zlibinc`, `MAINT`, `DO_LINK_MUTEX`, `DO_LINK_SERIALIZATION`, `PICFLAG`, `LD_PICFLAG`, `CET_HOST_FLAGS`, `pluginlibs`, `LIBGDIAGNOSTICS`, `ENABLE_LIBQUADMATH_SUPPORT`, `LINKER_HASH_STYLE`, `DIAGNOSTICS_COLOR_DEFAULT`, `DIAGNOSTICS_URLS_DEFAULT`, `gcc_driver_version`, `libgccjit_version`.
- Language/build-file variables: `subdirs`, `lang_opt_files`, `lang_specs_files`, `lang_tree_files`, `all_languages`, `all_compilers`, `all_outputs`, `all_lang_configurefrags`, `all_lang_makefrags`, `all_gtfiles`, `all_selected_languages`, `check_languages`, `selftest_languages`, `option_includes`.
- Generated files: `Make-hooks`, `option-includes.mk`, `.gdbinit`, and `gcc-driver-name.h`.
- Generated preprocessor macros include many `HAVE_*`, `TARGET_*`, `ENABLE_*`, `LD64_*`, and option string definitions appended to `confdefs.h`.

The script temporarily mutates and restores `CFLAGS`, `CXXFLAGS`, `LDFLAGS`, and `LIBS` around plugin, PIE, CET, and cross-header tests. Those save/restore pairs are important because later configure checks reuse the same shell variables.

## Dependencies

This chunk depends on earlier configure setup for:

- Canonical triplets and target metadata: `build`, `host`, `target`, `target_os`, `cpu_type`, `target_noncanonical`, `target_header_dir`, `tm_file`, `with_cpu`.
- Tool discoveries: `gcc_cv_as`, `gcc_cv_ld`, `gcc_cv_objdump`, `gcc_cv_readelf`, `gcc_cv_otool`, `gcc_cv_nm`, `ac_cv_prog_OBJDUMP`, `AR`, `CC`, `CXX`, `EGREP`, `AWK`, `SED`, `nm`, `dsymutil`, and `get_gcc_base_ver`.
- Toolchain identity flags: `in_tree_ld`, `in_tree_ld_is_elf`, `gcc_cv_gld_major_version`, `gcc_cv_gld_minor_version`, `gnu_ld`, `gas`, `solaris_ld`, `solaris_as`, `ld_is_gold`, `ld_is_mold`, `ld_is_wild`, `ld64_flag`, `dsymutil_flag`, `demangler_in_ld`, `as_32_opt`, `as_64_opt`, `ld_64_opt`, `fw_as_opt`, `target_type_format_char`.
- User/configure options parsed earlier or by this chunk: `enable_tls`, `enable_languages`, `enable_bootstrap`, `with_build_subdir`, `with_sysroot`, `with_headers`, `prefix`, `local_prefix`, `with_abi`, `enable_plugin`, `enable_host_shared`, `enable_host_pie`, `enable_host_bind_now`, and others.
- Source-tree files: language `config-lang.in`, `lang.opt`, `lang-specs.h`, `*-tree.def`, `opt-include.awk`, `BASE-VER`, `gdbinit.in`, `gdbasan.in`, and generated or configured `liblto_plugin.la`.
- Target headers in `$target_header_dir`, especially `features.h`, `bits/wordsize.h`, `bits/uClibc_config.h`, `sys/cdefs.h`, `sys/sdt.h`, and `sys/link_elf.h`.
- Autoconf helper functions/macros generated earlier in the script: `as_fn_error`, `ac_fn_cxx_try_compile`, `ac_fn_cxx_try_link`, `ac_fn_cxx_try_run`, `ac_fn_cxx_try_cpp`, `ac_fn_cxx_check_func`, and `$as_echo`.

## Risks and Edge Cases

- The line range starts in the tail of a previous probe. `HAVE_GNU_INDIRECT_FUNCTION` is emitted here, but the `gif` computation is outside this chunk.
- Generated shell conditionals are sensitive to unset variables. Several numeric comparisons assume parsed version components are non-empty once a given linker family is detected.
- Some probes infer support from `--help` output rather than compiling/linking a real program. This is fast but can mis-detect wrappers or linkers with incomplete help text.
- Some target probes intentionally assume support based on version thresholds for in-tree GNU ld/gas. If version variables are wrong, many downstream feature macros can be wrong.
- Cross builds often cannot run test programs. The chunk sometimes guesses conservatively (`initfini_array=no`) but sometimes assumes support for selected targets such as AArch64 Linux or cross CET.
- The TLS Windows `@secrel32` safety check deliberately hard-fails when it cannot verify linker behavior; tool absence can make otherwise plausible configurations fail.
- Darwin tests depend on whether build/host binaries can execute across compatible architectures; false positives or false negatives affect ld64 feature macros.
- Plugin support checks rely on exported symbol inspection by `objdump -T` or `nm -g`; stripped or unusual host toolchains may require `-rdynamic` or may disable plugin support.
- The language scan sources arbitrary `config-lang.in` fragments from selected front ends, so malformed language metadata can abort configure or produce incorrect `Make-hooks`.
- `Make-hooks`, `.gdbinit`, `option-includes.mk`, and `gcc-driver-name.h` are overwritten unconditionally.
- The LoongArch `.dtprelword` generated block appears suspicious in this generated configure text: the `then` branch contains assembly-looking lines instead of assigning `gcc_cv_as_loongarch_dtprelword=yes`, and the later define condition uses `!= yes`. This may be intentional output from a broken macro expansion or a generation artifact that needs comparison with `configure.ac`.
- The s390 excess-float-precision block is incomplete in this chunk; final defaults, macro definitions, and error handling are not visible here.

## Unresolved Cross-Chunk References

- Previous chunk computes `gif` and likely starts the GNU indirect-function support probe that this chunk finishes with `HAVE_GNU_INDIRECT_FUNCTION`.
- Previous chunks define most tool variables, target classification variables, Autoconf helpers, `enable_languages`, `target_header_dir`, linker kind flags, and assembler mode flags used throughout.
- Later chunk continues from the visible `ac_fn_cxx_try_compile` inside `gcc_cv_float_t_clamped_to_double` and should determine:
  - The final value of `gcc_cv_float_t_clamped_to_double`.
  - Whether `enable_s390_excess_float_precision` becomes old or new model.
  - Any macro emitted for s390 excess float precision.
- Later chunks also likely perform final `AC_SUBST` expansion, `config.status` generation, and output file creation that consume the variables assembled in this chunk.
