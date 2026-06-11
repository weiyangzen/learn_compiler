## `sources/binutils-gdb/bfd/configure.ac`
Purpose: top-level Autoconf recipe for `bfd`, driving host/target probing, feature defines, backend selection, corefile support, and generated make/config headers. Important symbols/config: `--enable-64-bit-bfd`, `--enable-targets`, `--enable-64-bit-archive`, `--with-mmap`, `--enable-separate-code`, `DEBUGDIR`, `TDEFINES`, `bfd_backends`, `bfd_machines`, `COREFILE`, `bfd_file_ptr`, and many `AC_DEFINE`s such as `USE_SECUREPLT`, `DEFAULT_LD_Z_SEPARATE_CODE`, `USE_MMAP`. Dependencies/integration: pulls in `version.m4`, `development.sh`, `configure.host`, `config.bfd`, libtool, gettext, zlib/zstd, and target-vector-to-`.lo` mappings that decide which backend/object files are built into libbfd. Risks/study notes: this is a large hand-maintained case table with quoting/sed shell tricks, so target drift, duplicate vector handling, and host/corefile special cases are the main maintenance hazards; follow the flow `target -> config.bfd -> selvecs/selarchs -> tb/ta -> substitutions`.

## `sources/binutils-gdb/bfd/corefile.c`
Purpose: generic public-facing core-file query helpers and default executable/core matching logic. Important symbols: `bfd_core_file_failing_command`, `bfd_core_file_failing_signal`, `bfd_core_file_pid`, `core_file_matches_executable_p`, and `generic_core_file_matches_executable_p`; all validate `bfd->format` and dispatch through `BFD_SEND` vtable hooks. Dependencies/integration: relies on `bfd.h`/`libbfd.h` core-backend methods and `filename_cmp`; this is the common shim used by format-specific core readers. Risks/study notes: the generic matcher intentionally returns `true` on uncertainty to suppress false warnings, so callers should not treat success as proof of identity.

## `sources/binutils-gdb/bfd/cpu-aarch64.c`
Purpose: defines the AArch64 `bfd_arch_info_type` chain plus custom compatibility, scanning, and special-symbol recognition. Important symbols: `compatible`, `scan`, `processors[]`, `bfd_aarch64_arch`, `bfd_aarch64_arch_llp64`, `bfd_aarch64_arch_ilp32`, `bfd_is_aarch64_special_symbol_name`, and the `LLP64_DEFAULT`/`AARCH64_DEFAULT` selection keyed off `DEFAULT_VECTOR`. Dependencies/integration: uses `libiberty` case-insensitive string helpers and `cpu-aarch64.h` symbol-type masks; this arch family is selected when AArch64 backends are compiled. Risks/study notes: compatibility explicitly forbids mixing ILP32 and LLP64 data models, and the default-arch choice depends on build-time vector macros rather than runtime policy.

## `sources/binutils-gdb/bfd/cpu-aarch64.h`
Purpose: small interface header for AArch64 ELF mapping/tag symbol recognition. Important symbols: `BFD_AARCH64_SPECIAL_SYM_TYPE_MAP`, `_TAG`, `_OTHER`, `_ANY`, and `bfd_is_aarch64_special_symbol_name`. Dependencies/integration: consumed by AArch64 backends or disassembly/symbol code that needs to classify `$x/$d/$m/$f/$p`-style names. Risks/study notes: the bitmask API is simple, but callers must pass the right allowed-type mask or the predicate becomes overly permissive/restrictive.

## `sources/binutils-gdb/bfd/cpu-alpha.c`
Purpose: registers Alpha architecture variants for disassembly/object classification. Important symbols: `bfd_alpha_arch`, `arch_info_struct[]`, and the `N` macro describing EV4/EV5/EV6 plus default `"alpha"`. Dependencies/integration: pure `bfd_arch_info_type` metadata with default BFD compatibility/scan behavior. Risks/study notes: comments note these machine entries mainly exist to support PALcode disassembly, so compatibility semantics are intentionally simple.

## `sources/binutils-gdb/bfd/cpu-amdgcn.c`
Purpose: declares AMD GCN GPU architecture variants as a long `bfd_arch_info_type` chain. Important symbols: `bfd_amdgcn_arch` defaulting to `gfx900`, `arch_info_struct[]` covering concrete generations (`gfx904`..`gfx1250`) and generic classes (`gfx9-generic`, etc.). Dependencies/integration: standard BFD arch metadata only; selected when AMDGCN ELF backends are enabled. Risks/study notes: the list is data-heavy and version-sensitive, so keeping machine-name coverage aligned with assembler/backend support is the main upkeep risk.

## `sources/binutils-gdb/bfd/cpu-arc.c`
Purpose: defines ARC arch variants and fixes compatibility semantics for ARCv2/EM/HS. Important symbols: `bfd_arc_arch`, `arch_info_struct[]`, and custom `arc_compatible`, which overrides `bfd_default_compatible` to return stable “most feature-rich” answers for GDB. Dependencies/integration: default scan/fill, but compatibility is ARC-specific because several names share the same `mach`. Risks/study notes: the key detail is deterministic compatibility direction; without it, callers that compare both argument orders can mis-diagnose compatibility.

## `sources/binutils-gdb/bfd/cpu-arm.c`
Purpose: main ARM arch metadata plus ARM-specific note-section handling, machine merging, and special-symbol recognition. Important symbols: `compatible`, `scan`, large `processors[]`, `bfd_arm_arch`, `bfd_arm_merge_machines`, `arm_check_note`, `bfd_arm_update_notes`, `bfd_arm_get_mach_from_notes`, `architectures[]`, and `bfd_is_arm_special_symbol_name`. Dependencies/integration: uses `libiberty`, `cpu-arm.h`, BFD section I/O (`bfd_get_section_by_name`, `bfd_malloc_and_get_section`, `bfd_set_section_contents`), and target note parsing for ELF/COFF ARM ports. Risks/study notes: note parsing is endian-aware and buffer-length-checked, but it only understands older architecture strings by design; newer ISA distinctions are expected to move to build attributes, not these notes.

## `sources/binutils-gdb/bfd/cpu-arm.h`
Purpose: public ARM helper declarations and mapping-symbol type masks. Important symbols: prototypes for `bfd_arm_merge_machines`, `bfd_arm_update_notes`, `bfd_arm_get_mach_from_notes`, and symbol-type masks `BFD_ARM_SPECIAL_SYM_TYPE_*`. Dependencies/integration: included by ARM backends and consumers that inspect ARM ELF mapping/tag symbols or note sections. Risks/study notes: the API exposes note-section mutation/parsing directly, so callers must provide the correct section name and writable BFD when updating.

## `sources/binutils-gdb/bfd/cpu-avr.c`
Purpose: describes AVR machine variants and a nontrivial compatibility policy. Important symbols: `bfd_avr_arch`, `arch_info_struct[]`, and `compatible`, which special-cases `avr6` incompatibility and specific pairings like `avr2`/`avr25`, `avr3`/`avr31`/`avr35`, `avr5`/`avr51`. Dependencies/integration: standard BFD arch registration used by AVR backends. Risks/study notes: compatibility is ABI-sensitive, not monotonic by machine number; the comments about GCC backward-compatibility forcing `addr_bits=22` are worth tracing when debugging address-size oddities.

## `sources/binutils-gdb/bfd/cpu-bfin.c`
Purpose: single-entry Blackfin architecture definition. Important symbols: exported `bfd_bfin_arch` with 16-bit word, 32-bit address, default compatibility/scan/fill. Dependencies/integration: minimal metadata used when Blackfin targets are compiled in. Risks/study notes: no machine variants or custom logic exist here, so any Blackfin-specific policy must live in format backends, not this file.

## `sources/binutils-gdb/bfd/cpu-bpf.c`
Purpose: registers BPF and XBPF architecture entries. Important symbols: `bfd_bpf_arch` as default and `bfd_xbpf_arch` chained as a secondary variant, both 64-bit word/address architectures. Dependencies/integration: standard arch metadata for BPF object support. Risks/study notes: compatibility is entirely default-based here, so any semantic distinction beyond machine IDs must be enforced elsewhere.

## `sources/binutils-gdb/bfd/cpu-cr16.c`
Purpose: single-machine CR16 architecture registration. Important symbols: `bfd_cr16_arch`. Dependencies/integration: plain `bfd_arch_info_type` export with default comparison/scan/fill. Risks/study notes: this file is intentionally minimal; there is no custom compatibility policy.

## `sources/binutils-gdb/bfd/cpu-cris.c`
Purpose: defines CRIS default/v32/common-v10-v32 architectures with a custom “lowest common denominator” compatibility function. Important symbols: `get_compatible`, `bfd_cris_arch`, `bfd_cris_arch_v32`, and `bfd_cris_arch_compat_v10_v32`. Dependencies/integration: pure arch metadata, but compatibility is shaped around linker/GDB behavior noted in comments. Risks/study notes: the disabled `#if 0` block documents a longstanding semantic mismatch between “warning” and “error” compatibility flows in the wider toolchain.

## `sources/binutils-gdb/bfd/cpu-crx.c`
Purpose: single-machine CRX architecture definition. Important symbols: `bfd_crx_arch`. Dependencies/integration: default arch metadata only. Risks/study notes: no variant chain or custom parsing exists.

## `sources/binutils-gdb/bfd/cpu-csky.c`
Purpose: registers C-SKY ABI v1/v2 processor names under one architecture family. Important symbols: `bfd_csky_arch` default `"csky"` and `arch_info_struct[]` for `ck510`, `ck610`, `ck801`..`ck860`, plus `csky:any`. Dependencies/integration: standard BFD metadata selected with C-SKY backends. Risks/study notes: compatibility is default-only, so ABI-v1/v2 incompatibility checks must happen outside this file if needed.

## `sources/binutils-gdb/bfd/cpu-d10v.c`
Purpose: D10V architecture family definition with TS2/TS3 variants. Important symbols: `bfd_d10v_arch`, `d10v_ts2_info`, `d10v_ts3_info`, and the `N` macro. Dependencies/integration: standard `bfd_arch_info_type` chain. Risks/study notes: address size is 18 bits, which is unusual and likely relevant for relocation/debugging issues.

## `sources/binutils-gdb/bfd/cpu-d30v.c`
Purpose: single-entry D30V architecture registration. Important symbols: `bfd_d30v_arch`. Dependencies/integration: plain BFD arch metadata. Risks/study notes: no custom compatibility or scan logic.

## `sources/binutils-gdb/bfd/cpu-dlx.c`
Purpose: single-entry DLX architecture registration. Important symbols: `bfd_dlx_arch`. Dependencies/integration: standard metadata consumed by DLX backends/tools. Risks/study notes: this file contains no policy beyond the static definition.

## `sources/binutils-gdb/bfd/cpu-epiphany.c`
Purpose: registers 32-bit and 16-bit Epiphany variants with different section alignment powers. Important symbols: `bfd_epiphany_arch` (32-bit default) and `bfd_epiphany16_arch`. Dependencies/integration: standard arch chain with no custom compatibility logic. Risks/study notes: alignment differs between variants (`2` vs `1`), so padding/section layout issues may trace back here.

## `sources/binutils-gdb/bfd/cpu-fr30.c`
Purpose: single FR30 architecture definition. Important symbols: `bfd_fr30_arch`. Dependencies/integration: default comparison/scan/fill only. Risks/study notes: none beyond static metadata.

## `sources/binutils-gdb/bfd/cpu-frv.c`
Purpose: FR-V architecture family definition spanning `frv`, `tomcat`, `simple`, `fr550`..`fr300`. Important symbols: `bfd_frv_arch` and the linked `arch_info_*` constants via `FRV_ARCH`. Dependencies/integration: standard arch family chain. Risks/study notes: ordering in the linked list encodes variant discovery; there is no custom compatibility reduction.

## `sources/binutils-gdb/bfd/cpu-ft32.c`
Purpose: FT32 architecture family with a default and `ft32b` variant. Important symbols: `bfd_ft32_arch` and `arch_info_struct[]`. Dependencies/integration: standard arch metadata. Risks/study notes: alignment power `2` differs from many other 32-bit targets.

## `sources/binutils-gdb/bfd/cpu-h8300.c`
Purpose: H8/300 family metadata plus custom name parsing, compatibility, and address padding. Important symbols: `h8300_scan`, `compatible`, `bfd_h8300_arch`, variant structs (`h8300h`, `h8300s`, `h8300sx`, etc.), and `bfd_h8300_pad_address`. Dependencies/integration: includes `cpu-h8300.h`; custom scan handles forms like `h8300sx`, `h8/300`, and `architecture:machine` linker-script style strings. Risks/study notes: compatibility intentionally rejects most mixed-mode links, and `bfd_h8300_pad_address` performs sign-extension rules that are easy to miss when debugging 16/24-bit address behavior.

## `sources/binutils-gdb/bfd/cpu-h8300.h`
Purpose: header exposing the H8/300 address-padding helper. Important symbols: `bfd_h8300_pad_address`. Dependencies/integration: used by H8/300 backends needing canonicalized 32-bit addresses. Risks/study notes: callers must understand that padding is machine-dependent and may sign-extend.

## `sources/binutils-gdb/bfd/cpu-hppa.c`
Purpose: defines HPPA 1.0/1.1/2.0 narrow/wide architecture variants. Important symbols: `bfd_hppa_arch`, `bfd_hppa10_arch`, `bfd_hppa20_arch`, `bfd_hppa20w_arch`. Dependencies/integration: standard arch chain. Risks/study notes: 32-bit vs 64-bit distinction is encoded directly in `bits_per_word/address`, with no custom compatibility logic here.

## `sources/binutils-gdb/bfd/cpu-i386.c`
Purpose: x86/x86-64 arch metadata plus padding-fill logic and compatibility rules. Important symbols: `bfd_i386_compatible`, `bfd_arch_i386_fill`, `bfd_arch_i386_short_nop_fill`, `bfd_arch_i386_long_nop_fill`, and the arch chain covering `i386`, `x86-64`, `x64-32`, `i8086`, and Intel-syntax variants. Dependencies/integration: uses `libiberty` `ARRAY_SIZE`; the fill callbacks provide linker section padding bytes, including multi-byte NOP sequences for code. Risks/study notes: compatibility rejects mixing `x64_32` and `x86_64`, and padding behavior depends on which arch entry was selected, so codegen differences can show up just from architecture choice.

## `sources/binutils-gdb/bfd/cpu-ia64-opc.c`
Purpose: operand insertion/extraction implementation and the IA-64 operand descriptor table used by BFD relocation support. Important symbols: many `ins_*`/`ext_*` helpers (`ins_reg`, `ins_immu`, `ins_imms_scaled`, `ins_cnt*`, etc.) and `elf64_ia64_operands[IA64_OPND_COUNT]`. Dependencies/integration: includes `../opcodes/ia64-opc.h`; comments explain it lives in BFD to avoid libopcode/libbfd circular dependencies, and it is textually included by `cpu-ia64.c`. Risks/study notes: this file is dense and correctness-sensitive around bitfield packing, sign extension, scaling, and range validation; study the helper family first, then how the operand table maps fields.

## `sources/binutils-gdb/bfd/cpu-ia64.c`
Purpose: registers IA-64 64-bit and ELF32 arch entries and incorporates the opcode/operand implementation. Important symbols: `bfd_ia64_arch`, `bfd_ia64_elf32_arch`, and the trailing `#include "cpu-ia64-opc.c"`. Dependencies/integration: couples arch metadata with IA-64 operand logic in a single compilation unit. Risks/study notes: the textual inclusion is non-obvious build structure; changes to operand code affect this object file directly.

## `sources/binutils-gdb/bfd/cpu-iamcu.c`
Purpose: defines Intel MCU (`iamcu`) arch entries, reusing i386 short-NOP fill behavior. Important symbols: `bfd_iamcu_arch`, `bfd_iamcu_arch_intel_syntax`, and external dependency `bfd_arch_i386_short_nop_fill`. Dependencies/integration: structurally similar to x86 family but uses `bfd_arch_iamcu`. Risks/study notes: it hardcodes `true` in the macro for both entries, so “default” semantics rely on scan behavior/order rather than only one default flag.

## `sources/binutils-gdb/bfd/cpu-ip2k.c`
Purpose: registers `ip2022ext` default and `ip2022` non-extended variants. Important symbols: `bfd_ip2k_arch`, `bfd_ip2k_nonext_arch`. Dependencies/integration: standard arch chain only. Risks/study notes: address size is 16 bits while word size is 32, so relocation/format code must not assume they track.

## `sources/binutils-gdb/bfd/cpu-iq2000.c`
Purpose: IQ2000 family definition with `iq2000` default and `iq10` secondary variant. Important symbols: `bfd_iq2000_arch`, `arch_info_struct`. Dependencies/integration: standard metadata used by IQ2000 backends. Risks/study notes: no custom compatibility is provided.

## `sources/binutils-gdb/bfd/cpu-kvx.c`
Purpose: defines KVX variants and custom compatibility across `usr` and `64` forms. Important symbols: `kvx_compatible`, `scan`, and the chain from `bfd_kvx_arch` through `kv3-2`, `kv4-1`, and `:64`/`:usr` variants. Dependencies/integration: custom scan only recognizes exact printable names or the default `"kvx"`. Risks/study notes: compatibility is intentionally narrow; only specific `kv3_1_64`/`kv3_1_usr` and `kv3_2_64`/`kv3_2_usr` pairings collapse, everything else avoids silent transmutation.

## `sources/binutils-gdb/bfd/cpu-lm32.c`
Purpose: single-machine LM32 architecture definition. Important symbols: `bfd_lm32_arch`. Dependencies/integration: plain `bfd_arch_info_type` export. Risks/study notes: comments are slightly more descriptive than many peers, but behavior is still default-only.

## `sources/binutils-gdb/bfd/cpu-loongarch.c`
Purpose: defines LoongArch64 default and LoongArch32 secondary entries. Important symbols: `bfd_loongarch_arch`, `bfd_loongarch32_arch`; comment notes the 64-bit machine number is intentionally larger to make LoongArch64 compatible with 32-bit under default comparison. Dependencies/integration: standard arch metadata. Risks/study notes: printable names use capitalized `"Loongarch32/64"` while architecture names are lowercase, so string matching behavior deserves attention.

## `sources/binutils-gdb/bfd/cpu-m10200.c`
Purpose: single MN10200 architecture registration. Important symbols: `bfd_mn10200_arch`. Dependencies/integration: plain metadata with 24-bit address size. Risks/study notes: unusual machine number literal `200` and 24-bit addressing are the main details to remember.

## `sources/binutils-gdb/bfd/cpu-m10300.c`
Purpose: MN10300 family definition extended with `am33` and `am33-2` variants. Important symbols: `bfd_mn10300_arch`, `bfd_am33_arch`, `bfd_am33_2_arch`. Dependencies/integration: standard arch chain only. Risks/study notes: machine naming differs between `name` (`am33_2`) and printable form (`am33-2`).

## `sources/binutils-gdb/bfd/cpu-m32c.c`
Purpose: defines M16C/M32C variants with custom scan behavior to prevent bare `"m32c"` from matching the M16C default. Important symbols: `m32c_scan`, `bfd_m32c_arch`, and secondary `arch_info_struct` for the real M32C. Dependencies/integration: uses `bfd_default_scan` as a fallback. Risks/study notes: this is a small but important correction to default scan semantics; without it, name resolution would prefer the wrong machine.

## `sources/binutils-gdb/bfd/cpu-m32r.c`
Purpose: M32R family registration for `m32r`, `m32rx`, and `m32r2`. Important symbols: `bfd_m32r_arch`, `arch_info_struct[]`, `M32R2_NEXT`. Dependencies/integration: standard arch chain. Risks/study notes: no custom compatibility means machine mixing policy is left to generic logic/backend checks.

## `sources/binutils-gdb/bfd/cpu-m68hc11.c`
Purpose: single-entry Motorola 68HC11 architecture definition. Important symbols: `bfd_m68hc11_arch`. Dependencies/integration: default metadata only. Risks/study notes: none beyond static parameters.

## `sources/binutils-gdb/bfd/cpu-m68hc12.c`
Purpose: 68HC12 family definition with default and `HCS12` variant. Important symbols: `bfd_m68hc12_arch`, `bfd_m68hc12s_arch`. Dependencies/integration: standard arch chain. Risks/study notes: word size is 16 but address size is 32, which may matter for relocation assumptions.

## `sources/binutils-gdb/bfd/cpu-m68k.c`
Purpose: the richest m68k-family metadata file, covering classic 68k, CPU32, Fido, and many ColdFire ISA combinations, plus feature conversion and compatibility logic. Important symbols: `bfd_m68k_arch`, `arch_info_struct[]`, `m68k_arch_features[]`, `bit_count`, `bfd_m68k_mach_to_features`, `bfd_m68k_features_to_mach`, and `bfd_m68k_compatible`; it also depends on opcode feature bits from `opcode/m68k.h`. Dependencies/integration: used by backends/linkers to choose merged machines and to translate between feature masks and BFD machine IDs. Risks/study notes: `bfd_m68k_features_to_mach` appears to assign `superset` in both the “extra” and “missing” branches, leaving `subset` unused; even if intentional or latent, that is the first place to inspect when feature-to-machine mapping looks wrong.

## `sources/binutils-gdb/bfd/cpu-m68k.h`
Purpose: header exporting the m68k feature/machine conversion helpers. Important symbols: `bfd_m68k_mach_to_features`, `bfd_m68k_features_to_mach`. Dependencies/integration: included by m68k backends or tools that need machine-feature translation. Risks/study notes: callers rely on the feature table in `cpu-m68k.c`, so any new machine must update both sides.

## `sources/binutils-gdb/bfd/cpu-m9s12x.c`
Purpose: single-entry 9S12X architecture definition. Important symbols: `bfd_m9s12x_arch`. Dependencies/integration: default metadata only. Risks/study notes: no machine variants or custom policy.

## `sources/binutils-gdb/bfd/cpu-m9s12xg.c`
Purpose: single-entry 9S12-XGATE coprocessor architecture definition. Important symbols: `bfd_m9s12xg_arch`. Dependencies/integration: separate architecture ID from `m9s12x`, despite similar size/alignment. Risks/study notes: this split means tools must distinguish host CPU vs coprocessor objects explicitly.

## `sources/binutils-gdb/bfd/cpu-mcore.c`
Purpose: single-entry MCore architecture definition. Important symbols: `bfd_mcore_arch`. Dependencies/integration: standard metadata with capitalized `"MCore"` names. Risks/study notes: string case may matter for callers that do not use default scan helpers consistently.

## `sources/binutils-gdb/bfd/cpu-mep.c`
Purpose: MEP family registration with default `mep`, plus `h1` and `c5` variants. Important symbols: `bfd_mep_arch`, `bfd_h1_arch`, `bfd_c5_arch`, and the `MA` macro. Dependencies/integration: standard BFD arch chain. Risks/study notes: no custom compatibility logic is present, so variant merging policy is generic.

## `sources/binutils-gdb/bfd/cpu-metag.c`
Purpose: single-entry Meta architecture definition. Important symbols: `bfd_metag_arch`. Dependencies/integration: default arch metadata only. Risks/study notes: none beyond static registration.

## `sources/binutils-gdb/bfd/cpu-microblaze.c`
Purpose: single-entry MicroBlaze architecture registration. Important symbols: `bfd_microblaze_arch`. Dependencies/integration: standard metadata with printable name `"MicroBlaze"`. Risks/study notes: only one machine is exposed here; versioning likely lives elsewhere.

## `sources/binutils-gdb/bfd/cpu-mips.c`
Purpose: large MIPS arch-family definition with many machine variants and a deliberately weak compatibility function. Important symbols: `mips_compatible`, `bfd_mips_arch`, `arch_info_struct[]`, and the enum indexing the chained machine entries (`mips3000` through `micromips`). Dependencies/integration: compatibility comments defer real machine checks to `_bfd_mips_elf_merge_private_bfd_data`, so this file mainly provides lookup/name metadata. Risks/study notes: because `mips_compatible` ignores `bits_per_word` and mostly returns `a`, many “is this link valid?” answers are intentionally postponed to ELF backend code.

## `sources/binutils-gdb/bfd/cpu-mmix.c`
Purpose: single-entry MMIX architecture definition. Important symbols: `bfd_mmix_arch`. Dependencies/integration: default BFD arch metadata only. Risks/study notes: comments note lower-case naming is by convention, which matters for string-based tooling.

## `sources/binutils-gdb/bfd/cpu-moxie.c`
Purpose: single-entry Moxie architecture registration. Important symbols: `bfd_moxie_arch`. Dependencies/integration: standard metadata export. Risks/study notes: none beyond static definition.

## `sources/binutils-gdb/bfd/cpu-msp430.c`
Purpose: MSP430 family metadata with a compatibility rule that always prefers the larger `mach`. Important symbols: `compatible`, `bfd_msp430_arch`, and `arch_info_struct[]` covering many device classes plus `MSP430X`. Dependencies/integration: standard arch chain used by MSP430 object support. Risks/study notes: this monotonic compatibility model assumes later/larger machines are supersets; if an ISA quirk breaks that assumption, bugs would surface here.

## `sources/binutils-gdb/bfd/cpu-mt.c`
Purpose: MT/MS1/MS2 architecture family definition. Important symbols: `bfd_mt_arch` and `arch_info_struct[2]` for `ms1-003` and `ms2`. Dependencies/integration: standard BFD arch chain. Risks/study notes: unusual global `arch_info_struct` export without `static` means symbol visibility may be broader than necessary.

## `sources/binutils-gdb/bfd/cpu-nds32.c`
Purpose: NDS32 family registration for `n1`, `n1h`, `n1h_v2`, `n1h_v3`, and `n1h_v3m`. Important symbols: `bfd_nds32_arch`, `arch_info_struct[]`, and the `NEXT` macros. Dependencies/integration: includes `elf-bfd.h` but does not use it visibly in this snippet; otherwise standard arch metadata. Risks/study notes: the include may indicate tight coupling with ELF-private types elsewhere, but this file itself only defines names/order.

## `sources/binutils-gdb/bfd/cpu-nfp.c`
Purpose: NFP family definition with strict exact-machine compatibility. Important symbols: `bfd_nfp_compatible`, `bfd_nfp_arch` (`NFP-6xxx`), and secondary `arch_info_struct` (`NFP-32xx`). Dependencies/integration: standard chain, but comparison differs from default by requiring exact `mach` equality. Risks/study notes: unlike many families, there is no “default can morph” logic here, so mixed-generation links are rejected early.

## `sources/binutils-gdb/bfd/cpu-ns32k.c`
Purpose: ns32k arch metadata plus displacement/immediate encoding helpers and relocation engines specialized for ns32k storage formats. Important symbols: `bfd_ns32k_arch`, `_bfd_ns32k_get_displacement`, `_bfd_ns32k_put_displacement`, `_bfd_ns32k_get_immediate`, `_bfd_ns32k_put_immediate`, `do_ns32k_reloc`, `_bfd_do_ns32k_reloc_contents`, `_bfd_ns32k_reloc_disp`, `_bfd_ns32k_reloc_imm`, and `_bfd_ns32k_final_link_relocate`. Dependencies/integration: includes `ns32k.h`; these helpers are backend-facing relocation primitives, not just metadata, and they encode ns32k-specific variable-width storage rules. Risks/study notes: this is one of the highest-risk files here because relocation math, overflow checking, COFF special cases, and custom bit encodings all coexist.

## `sources/binutils-gdb/bfd/cpu-or1k.c`
Purpose: OpenRISC 1000 family definition with `or1k` and `or1knd` variants. Important symbols: `bfd_or1k_arch`, `bfd_or1knd_arch`. Dependencies/integration: standard arch chain. Risks/study notes: both `arch_name` and `printable_name` come from the same `PRINT` parameter, so naming is flatter than in most files.

## `sources/binutils-gdb/bfd/cpu-pdp11.c`
Purpose: single-entry PDP-11 architecture definition. Important symbols: `bfd_pdp11_arch`. Dependencies/integration: standard BFD metadata only. Risks/study notes: alignment is 1 (16-bit), matching the target’s word granularity.

## `sources/binutils-gdb/bfd/cpu-pj.c`
Purpose: single-entry PicoJava architecture definition. Important symbols: `bfd_pj_arch`. Dependencies/integration: default metadata only. Risks/study notes: minimal file; no variant management.

## `sources/binutils-gdb/bfd/cpu-powerpc.c`
Purpose: PowerPC arch-family metadata plus PPC/RS6000 compatibility and PPC-specific NOP fill. Important symbols: `powerpc_compatible`, `bfd_arch_ppc_nop_fill`, and `bfd_powerpc_archs[]`, which must keep default 32/64 ordering aligned with backend expectations and includes a special VLE entry. Dependencies/integration: uses `BFD_DEFAULT_TARGET_SIZE` to choose the default entry at build time; compatible with `bfd_arch_rs6000` when the RS6000 machine is common enough. Risks/study notes: array ordering is semantically significant per comments, and fill behavior depends on endianness and 4-byte alignment.

## `sources/binutils-gdb/bfd/cpu-pru.c`
Purpose: single-entry PRU architecture definition. Important symbols: `bfd_pru_arch`. Dependencies/integration: standard metadata only. Risks/study notes: none beyond static definition.

## `sources/binutils-gdb/bfd/cpu-riscv.c`
Purpose: RISC-V arch metadata, relaxed scan logic for `rv32/rv64` extension strings, spec-version tables, and mapping-symbol recognition. Important symbols: `riscv_compatible`, `riscv_scan`, `bfd_riscv_arch`, `arch_info_struct[]`, `riscv_isa_specs[]`, `riscv_priv_specs[]`, `riscv_get_priv_spec_class_from_numbers`, and `riscv_elf_is_mapping_symbols`. Dependencies/integration: includes `cpu-riscv.h`; real machine compatibility is deferred to `_bfd_riscv_elf_merge_private_bfd_data`, while this file handles name/spec classification. Risks/study notes: the default arch is `riscv` with machine `0` but 64-bit widths, and scan intentionally ignores trailing extension text only for non-default entries.

## `sources/binutils-gdb/bfd/cpu-riscv.h`
Purpose: interface/header for RISC-V ISA and privileged-spec version mapping. Important symbols: `enum riscv_spec_class`, `struct riscv_spec`, exported spec arrays, macros `RISCV_GET_SPEC_CLASS`, `RISCV_GET_SPEC_NAME`, and helpers `RISCV_GET_ISA_SPEC_CLASS`, `RISCV_GET_PRIV_SPEC_CLASS`, `RISCV_GET_PRIV_SPEC_NAME`. Dependencies/integration: used by code that parses or emits RISC-V attribute/spec metadata. Risks/study notes: the macros depend on enum ordering matching array ordering; adding a spec requires synchronized edits.

## `sources/binutils-gdb/bfd/cpu-rl78.c`
Purpose: single-entry RL78 architecture definition. Important symbols: `bfd_rl78_arch`. Dependencies/integration: standard BFD metadata. Risks/study notes: none beyond static registration.

## `sources/binutils-gdb/bfd/cpu-rs6000.c`
Purpose: RS/6000 arch-family metadata with explicit compatibility toward common PowerPC. Important symbols: `rs6000_compatible`, `bfd_rs6000_arch`, and `arch_info_struct[]` for `rs1`, `rsc`, `rs2`. Dependencies/integration: mirrors the PPC side of the PPC/RS6000 relationship; when `mach == bfd_mach_rs6k`, it accepts the PowerPC common architecture. Risks/study notes: cross-family compatibility is asymmetric by design, so inspect both this file and `cpu-powerpc.c` when debugging PPC/RS6000 merges.

## `sources/binutils-gdb/bfd/cpu-rx.c`
Purpose: RX family definition with versioned `v2`/`v3` secondary entries. Important symbols: `bfd_rx_arch` and `arch_info_struct[2]`. Dependencies/integration: standard metadata chain, with differing section alignments for default vs explicit versions. Risks/study notes: default `"rx"` uses alignment `4` while `rx:v2`/`rx:v3` use `3`, which can affect linker padding.

## `sources/binutils-gdb/bfd/cpu-s12z.c`
Purpose: single-entry S12Z architecture definition. Important symbols: `bfd_s12z_arch`. Dependencies/integration: default BFD metadata only. Risks/study notes: 24-bit address size is the main nonstandard detail.
