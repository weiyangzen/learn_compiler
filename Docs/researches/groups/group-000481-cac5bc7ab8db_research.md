## `sources/binutils-gdb/include/elf/loongarch.h`
- Purpose: LoongArch ELF ABI contract for binutils/BFD. It defines a very large relocation enum spanning dynamic linker relocs, static text/non-text relocs, relaxation markers, CFA/debug relocs, TLS/TLSDESC, and LA32R-specific forms; it also defines `e_flags` ABI/object-version masks and helper macros such as `EF_LOONGARCH_IS_DOUBLE_FLOAT`.
- Dependencies/integration: Uses `elf/reloc-macros.h` to generate the relocation enum and includes `libiberty.h`; this header is the shared numeric source of truth for assembler, linker, loader, and readelf-style consumers.
- Risks/study notes: Numeric stability is critical because many relocs are externally visible ABI. The file mixes emitted relocs with linker-internal relaxation markers (`RELAX`, `DELETE`, `ALIGN`), so study code must distinguish “real object-file ABI” from relocation-pipeline bookkeeping.

## `sources/binutils-gdb/include/elf/m32c.h`
- Purpose: Minimal M32C relocation and flag definitions: basic absolute/PC-relative relocs, a few split-address forms, and linker-relaxation markers such as `R_M32C_RL_JUMP`.
- Important config: `EF_M32C_CPU_*` encodes CPU selection in `e_flags`; `M32C_DATA_*` and `M32C_INSN_*` encode address-space discrimination rules called out in comments.
- Risks/study notes: The relaxation relocs are non-semantic markers for linker transforms, not ordinary fixups. The data-vs-instruction space masking is ABI-significant and easy to mishandle if address arithmetic is treated as flat.

## `sources/binutils-gdb/include/elf/m32r.h`
- Purpose: M32R ELF definitions with both legacy REL and newer RELA relocation namespaces, plus GOT/PLT/dynamic relocs and architecture/instruction capability flags.
- Integration role: Also defines processor-specific section index/flag extensions such as `SHN_M32R_SCOMMON` and `SHF_M32R_CAN_RELAX`, so this header informs both relocation logic and section semantics.
- Risks/study notes: The “for backwards compatibility” comments matter: old REL numbers remain ABI surface even when RELA is preferred. `e_flags` packs both architecture generation and instruction-feature bits, so mergers must mask fields correctly.

## `sources/binutils-gdb/include/elf/m68hc11.h`
- Purpose: ELF ABI header for 68HC11/68HC12, defining relocations, ABI/machine bits in `e_flags`, and `st_other` tags for far functions and interrupt handlers.
- Important symbols: `EF_M68HC11_CAN_MERGE_MACH` and `EF_M68HC11_MERGE_MACH` encode linker policy for combining generic vs specific machine variants; `STO_M68HC12_FAR` and `STO_M68HC12_INTERRUPT` affect call/return and debugger stack handling.
- Risks/study notes: Machine merging is not a plain equality check. Some relocs are HC12-specific while the file covers both families, so backend code must gate behavior on machine flags, not just relocation names.

## `sources/binutils-gdb/include/elf/m68k.h`
- Purpose: MC68k relocation table covering classic absolute/PC-relative forms, GOT/PLT, dynamic relocations, and TLS models; also defines `e_flags` architecture/ColdFire encoding and one GNU object-attribute tag.
- Integration role: Shared ABI constants for assembler/linker/loader, especially the split between top 24 bits for architecture and low 8 bits for ColdFire subfeatures.
- Risks/study notes: The architecture encoding is non-uniform: generic M68K and ColdFire variants occupy different bit regions. TLS relocation families are complete enough that code must distinguish static vs dynamic TLS sequences, not just “TLS present”.

## `sources/binutils-gdb/include/elf/mcore.h`
- Purpose: Small MCore ABI header: relocation enum plus `SHF_MCORE_NOREAD` section flag.
- Dependencies/integration: Uses only `elf/reloc-macros.h`; it is a thin numeric contract layer for MCore backends.
- Risks/study notes: Header guard is `_ELF_MORE_H`, which looks like a typo for MCORE and could confuse maintainers. The file is intentionally sparse, so any higher-level behavior must come from backend code, not assumed from this header.

## `sources/binutils-gdb/include/elf/mep.h`
- Purpose: MeP ELF ABI definitions with relocations, section flag `SHF_MEP_VLIW`, and dense `e_flags` bitfields for CPU, coprocessor, library status, and configuration index.
- Integration role: Comments explicitly state they are parsed by `bfd/mep-relocs.pl` to build parts of `bfd/elf32-mep.c`, so comment format is part of the build contract, not just documentation.
- Risks/study notes: Editing relocation comments can break code generation tooling. `EF_MEP_ALL_FLAGS` suggests backends validate the full bitmask, so adding bits is ABI-sensitive.

## `sources/binutils-gdb/include/elf/metag.h`
- Purpose: Meta relocations for absolute, relative, GOT/PLT/PIC, dynamic, and TLS fixups, including older “REGxxOP” compatibility names.
- Integration role: Serves as the canonical relocation-number map for Meta ELF consumers.
- Risks/study notes: The header preserves backward-compatibility spellings and numbering; renumbering or removing “compatibility” relocs would break old objects even if newer code paths do not emit them.

## `sources/binutils-gdb/include/elf/microblaze.h`
- Purpose: MicroBlaze relocation definitions, including absolute/PC-relative forms, GOT/PLT/dynamic relocs, and TLS families.
- Important symbols: `RO_SDA_ANCHOR_NAME` and `RW_SDA_ANCHOR_NAME` encode the canonical linker-visible SDA base symbols; `SHF_MICROBLAZE_NOREAD` extends section semantics.
- Risks/study notes: The presence of SDA anchors means small-data handling is part of ABI, not a backend-only convention. Several relocs are text-vs-GOT specific (`TEXTREL_*`, `GOTOFF_*`), so code generation must match exact storage domain.

## `sources/binutils-gdb/include/elf/mips.h`
- Purpose: The richest header in this set: MIPS relocations for classic MIPS, MIPS16, microMIPS, TLS, VxWorks-specific relocs, many processor-specific section/program/dynamic tags, symbol-`st_other` encodings, and ABI/ASE/ISA metadata structures.
- Important symbols/configuration: `EF_MIPS_*` packs PIC, ABI, architecture, ASE, machine variant, FP64/NaN2008; section types like `SHT_MIPS_OPTIONS`, `SHT_MIPS_ABIFLAGS`, `SHT_MIPS_XHASH` and structs such as `Elf32_RegInfo`, `Elf_External_ABIFlags_v0`, and special 64-bit relocation layouts (`Elf64_Mips_*Rel[a]`) are central ABI surfaces.
- Dependencies/integration: Declares many BFD swap routines and uses BFD integer types, so this header is both a format spec and part of the C API between generic ELF code and MIPS backends.
- Risks/study notes: This file mixes emitted ABI entities with linker metadata and legacy IRIX/SGI extensions; consumers must not cherry-pick fields casually. Visible macro `#define ELF32_MS_FLAGS(i)     (i) & 0xff)` looks malformed and precedence-unsafe, making it a notable maintenance hazard.

## `sources/binutils-gdb/include/elf/mmix.h`
- Purpose: MMIX ABI header covering relocations, section/symbol conventions for register-backed symbols, and MMO-specific constants.
- Important symbols: `SHN_REGISTER`, `.MMIX.reg_contents` naming constants, `MMIX_LOC_SECTION_START_SYMBOL_PREFIX`, and `MMIX_START_SYMBOL_NAME` describe nonstandard symbol/section protocols used at link time.
- Integration role: Optionally declares linker hooks (`_bfd_mmix_*`) when `BFD_ARCH_SIZE` is present, so the header bridges raw ELF constants and MMIX-specific linker phases.
- Risks/study notes: MMIX uses ELF sections to model architectural registers and special spec-data streams; this is more than ordinary relocation numbering. Comments imply strict value ranges for register-backed symbols that backends must validate.

## `sources/binutils-gdb/include/elf/mn10200.h`
- Purpose: Minimal MN10200 ABI: only basic absolute and PC-relative relocation numbers.
- Integration role: Pure relocation-number contract via `elf/reloc-macros.h`; no extra flags or section semantics are defined here.
- Risks/study notes: Because the file is so small, any richer ABI behavior must live elsewhere. This header is mainly useful as the canonical numbering source.

## `sources/binutils-gdb/include/elf/mn10300.h`
- Purpose: MN10300 relocation set including GOT/PLT, dynamic, TLS, relaxation/alignment, and machine-variant flags.
- Important config: `EF_MN10300_MACH` reserves the machine-variant field with concrete values for `MN10300`, `AM33`, and `AM33_2`.
- Risks/study notes: `R_MN10300_SYM_DIFF` and `R_MN10300_ALIGN` show the linker/debug-relaxation layer leaks into the relocation namespace. Variant flags are Cygnus-defined rather than a broader standard, so compatibility depends on toolchain agreement.

## `sources/binutils-gdb/include/elf/moxie.h`
- Purpose: Very small Moxie ABI header with only `R_MOXIE_NONE`, `R_MOXIE_32`, and `R_MOXIE_PCREL10`.
- Integration role: Canonical relocation numbering for Moxie backends.
- Risks/study notes: Sparse headers like this are easy to over-interpret; visible ABI surface is tiny, so most semantics must be inferred from backend implementation rather than this file.

## `sources/binutils-gdb/include/elf/msp430.h`
- Purpose: MSP430/MSP430X ABI definitions covering machine IDs in `e_flags`, TI/GNU attribute tags and values, section types, and two relocation enums: legacy MSP430 and extended MSP430X.
- Important symbols/configuration: `SHT_MSP430_ATTRIBUTES`, TI section types, ABI tags like `OFBA_MSPABI_Tag_ISA`, and GNU tag `Tag_GNU_MSP430_Data_Region` govern object compatibility beyond plain relocations.
- Risks/study notes: The file has two relocation namespaces that partially alias each other conceptually but not numerically. Large-memory/data-region settings are ABI-significant; tooling must merge attributes, not just CPU IDs.

## `sources/binutils-gdb/include/elf/mt.h`
- Purpose: MS1/MS2 (“MT”) relocation numbers, CPU flags, and fixed hardware-stack constants.
- Important symbols: `EF_MT_CPU_*` selects CPU generation; `MT_STACK_VALUE` and `MT_STACK_SIZE` expose architectural memory-mapped stack placement.
- Risks/study notes: The stack constants are ABI assumptions visible to tools, not just backend implementation details. CPU mask is tiny, so any future expansion needs careful flag allocation.

## `sources/binutils-gdb/include/elf/nds32.h`
- Purpose: Large NDS32 ABI header with REL/RELA relocations, GOT/PLT, many relaxation-only relocs, TLS/TLSDESC families, and a dense `e_flags` layout for architecture/configuration/ABI/ELF-version.
- Important config: `EF_NDS_ARCH`, `EF_NDS_INST`, `EF_NDS_ABI`, and `EF_NDS32_ELF_VERSION` partition `e_flags`; feature bits cover FPU, DSP, ZOL, PIC, reduced regs, etc.
- Integration role: This is both the public relocation namespace and the backend’s feature-negotiation contract; many relocs are explicitly marked obsolete yet preserved numerically.
- Risks/study notes: The namespace contains many linker-only relaxation markers from `192+`; emitted relocs and transform markers must be separated. There are visible typos/comments (“CONFUGURAION”, “Encription”), suggesting maintainers should trust numbers/macros more than prose.

## `sources/binutils-gdb/include/elf/nfp.h`
- Purpose: NFP-specific ELF extensions: custom file types, chip-family `e_flags`, section types/flags/info encodings, init-register data structures, and two relocation enums (`nfp3200` and generic `nfp`).
- Dependencies/integration: Includes `bfd.h`, `elf/common.h`, `elf/reloc-macros.h`, and `<stdint.h>`; unlike most headers here, it defines structured loader-facing metadata (`Elf_Nfp_InitRegEntry`, `Elf_Nfp_MeConfig`).
- Risks/study notes: Section `sh_flags` and `sh_info` upper/lower bitfields carry substantial semantics, so generic ELF tooling can easily lose meaning if it treats them opaquely. There are two architecture families with overlapping but distinct CPP target IDs and relocation enums.

## `sources/binutils-gdb/include/elf/nios2.h`
- Purpose: Nios II relocation table with shared R1/R2 relocs, R2-only compressed/alternate encodings, TLS/dynamic relocs, section flag `SHF_NIOS2_GPREL`, dynamic tag `DT_NIOS2_GP`, and architecture `e_flags`.
- Important note: The comment says relocation order must match `elf_nios2_howto_table_rel` lookup order, making enum ordering—not just numbering—a contract.
- Risks/study notes: Backend lookup dependence on order is a maintenance trap. `R_NIOS2_ILLEGAL` is a sentinel-like final reloc, so code should not assume dense valid ranges.

## `sources/binutils-gdb/include/elf/or1k.h`
- Purpose: OR1K relocation definitions including classic absolute/PC-relative, GOT/PLT, dynamic relocations, multiple TLS models, and newer page/low13 forms.
- Important config: `EF_OR1K_NODELAY` is the only visible `e_flags` bit here, so most ABI richness sits in relocation selection rather than header flags.
- Risks/study notes: The file mixes several split-immediate schemes (`HI16`, `AHI16`, `SLO16`, `PG21`, `LO13`) that likely map to distinct instruction encodings; codegen must select the exact family, not treat them as formatting variants.

## `sources/binutils-gdb/include/elf/pj.h`
- Purpose: picoJava relocation numbers plus a few architecture/calling-convention flags in `e_flags`.
- Important symbols: `EF_PICOJAVA_NEWCALLS` and `EF_PICOJAVA_GNUCALLS` encode ABI-level calling convention variants.
- Risks/study notes: Numeric gaps in relocation values are visible and presumably ABI-preserved. Calling-convention flags imply link compatibility is not reducible to machine ID alone.

## `sources/binutils-gdb/include/elf/ppc.h`
- Purpose: 32-bit PowerPC ELF ABI header with core relocations, TLS families, embedded-ABI relocs, VLE relocs, GNU extensions, dynamic tags, flags, and object attributes.
- Important config: `IS_PPC_TLS_RELOC`, `DT_PPC_GOT`, `DT_PPC_OPT`, `EF_PPC_EMB`, `PF_PPC_VLE`, `SHF_PPC_VLE`, and GNU attribute tags (`Tag_GNU_Power_ABI_*`) are key integration points.
- Risks/study notes: Some relocs are explicitly internal-only when `RELOC_MACROS_GEN_FUNC` is not set (`R_PPC_RELAX*`, `R_PPC_16DX_HA`), so generated readelf name tables and compiled enums intentionally differ. VLE adds section- and relocation-level mode distinctions that generic PPC handling can miss.

## `sources/binutils-gdb/include/elf/ppc64.h`
- Purpose: PPC64 ABI header defining relocations across classic ELFv1, TLS, ELFv2, Power9/Power10 additions, inline local-entry encoding helpers, and PPC64-specific dynamic tags.
- Important symbols: `EF_PPC64_ABI`, `STO_PPC64_LOCAL_MASK`, `ppc64_decode_local_entry`, `PPC64_LOCAL_ENTRY_OFFSET`, and `DT_PPC64_*` govern function-entry semantics and loader/linker optimization metadata.
- Integration role: The inline helpers make this header more than constants; callers can compute local-entry byte offsets from `st_other` directly.
- Risks/study notes: As with PPC32, some relocs are internal-only under non-generator mode. ELFv2 local-entry bits are subtle ABI semantics, not decorative metadata; mishandling them breaks TOC setup and function entry selection.

## `sources/binutils-gdb/include/elf/pru.h`
- Purpose: TI PRU relocation numbers, including PMEM-specific forms and GNU-added diff/8-bit relocs.
- Integration role: Small ABI contract for assembler/linker; no extra flags are defined beyond the relocation namespace.
- Risks/study notes: The namespace is sparse and non-dense, with GNU extensions starting at `64`. PMEM vs generic addressing is encoded in relocation choice, so consumers must preserve memory-space distinctions.

## `sources/binutils-gdb/include/elf/reloc-macros.h`
- Purpose: Core metaprogramming header used by almost every target header here. It can either generate relocation enums or, when `RELOC_MACROS_GEN_FUNC` is defined, generate relocation-number-to-string functions used by tools like `readelf`.
- Important mechanics: `RELOC_NUMBER`, `FAKE_RELOC`, `EMPTY_RELOC`, and `END_RELOC_NUMBERS` change meaning by mode. In enum mode, fake/empty entries still affect symbol values; in function mode, `FAKE_RELOC` and `EMPTY_RELOC` are suppressed from the switch.
- Risks/study notes: The comment about `END_RELOC_NUMBERS` sentinel values is crucial; a synonym/fake reloc placed last can silently make the end symbol misleading. This header explains why many target files carry “internal only” or “fake” reloc names.

## `sources/binutils-gdb/include/elf/riscv.h`
- Purpose: RISC-V ELF ABI header with dynamic/static relocations, relaxation-related relocs, `e_flags` for RVC/FP ABI/RVE/TSO, section/program types for attributes, object attribute tags, and `STO_RISCV_VARIANT_CC`.
- Dependencies/integration: Uses `elf/reloc-macros.h` plus `libiberty.h`; shared by assembler/linker/dynamic-loader/readelf layers.
- Risks/study notes: After the enum, the header redefines several names (`R_RISCV_RVC_LUI`, `R_RISCV_GPREL_I`, etc.) as internal relaxation macros beyond `R_RISCV_max`; that name reuse is easy to trip over in code review and preprocessing. `R_RISCV_DELETE*` are internal-only pipeline markers, not public ABI relocs.

## `sources/binutils-gdb/include/elf/rl78.h`
- Purpose: RL78 ABI header with many typed relocation families for data, PC-relative fields, linker-relaxation markers, and a mini expression language (`R_RL78_OPadd`, `R_RL78_OPsub`, etc.) for complex relocs.
- Important config: `e_flags` include CPU/ABI feature bits like `E_FLAG_RL78_G10/G13/G14`; `RL78_RELAXA_*` defines addend encoding for `R_RL78_RH_RELAX`.
- Risks/study notes: Comments explicitly warn about extra internal linker relocs in `elf32-rl78.c`; this header is only part of the relocation story. Complex reloc opcodes mean relocation processing is expression-based, not just “write symbol+addend”.

## `sources/binutils-gdb/include/elf/rx.h`
- Purpose: RX ABI header closely parallel to RL78: preliminary/simple relocs, Red Hat extensions, complex expression relocs, CPU/ABI `e_flags`, and relaxation addend encodings.
- Important symbols: `R_RX_RH_RELAX` plus `RX_RELAXA_*` encode linker relaxation metadata; `E_FLAG_RX_*` capture DSP, PID, ABI, string-instruction, and ISA-version properties.
- Risks/study notes: `EF_RX_CPU_RX` visibly overlaps conceptually with later `E_FLAG_RX_*` bits, and the comment notes a collision concern. Like RL78, relocation processing is richer than plain fixups because of embedded expression opcodes.

## `sources/binutils-gdb/include/elf/s12z.h`
- Purpose: Very small S12Z relocation namespace with only seven named relocations beyond `NONE`.
- Integration role: Pure numbering contract for the backend.
- Risks/study notes: `R_S12Z_UKNWN_2` is an obvious placeholder/unknown-name artifact, so downstream code likely carries legacy terminology. Sparse documentation here means behavior must be learned from emitter/consumer implementations.

## `sources/binutils-gdb/include/elf/s390.h`
- Purpose: S/390 ELF header with register-role constants, `EF_S390_HIGH_GPRS`, a processor-specific program header, rich relocation families including DBL-shifted encodings, GOT/PLT, TLS, and one GNU object attribute tag.
- Important symbols: `STACK_REG`, `BACKL_REG`, `BASE_REG`, and `GOT_REG` expose ABI register assignments directly in the header.
- Risks/study notes: Several relocations encode “shifted by 1” semantics in their names/comments; consumers must preserve architectural scaling rules. TLS handling is extensive and includes tagging relocs such as `R_390_TLS_LOAD`, not just address materialization forms.

## `sources/binutils-gdb/include/elf/score.h`
- Purpose: Score ELF ABI constants spanning instruction-parity markers, PIC/fixdep flags, processor-specific sections/dynamic tags, and relocations.
- Important config: `EF_SCORE_MACH`, `EF_SCORE_PIC`, `EF_SCORE_FIXDEP`, `GP_DISP_LABEL`, `SHF_SCORE_*`, and `DT_SCORE_*` show that this header covers both codegen model and dynamic-link metadata.
- Risks/study notes: The file interleaves ISA-format constants (`OPC_*`) with ELF ABI metadata, so it is partly an instruction-layout helper header. Section/dynamic tag definitions resemble MIPS-style GOT bookkeeping, implying specialized linker/runtime behavior.

## `sources/binutils-gdb/include/elf/sh.h`
- Purpose: SuperH ELF header with machine-to-`e_flags` mapping, helper function declarations for flag conversion, FDPIC/PIC flags, and a very large relocation namespace spanning SH compact, SHmedia, TLS, GOT/PLT, function descriptors, and relaxation/debug markers.
- Integration role: `EF_SH_BFD_TABLE`, `sh_find_elf_flags`, and `sh_elf_get_flags_from_mach` make this header an explicit bridge between ELF metadata and BFD machine IDs.
- Risks/study notes: The relocation space uses many `FAKE_RELOC` invalid-range markers, so name tables and enum values need careful interpretation. FDPIC and function-descriptor relocs mean plain “symbol address” assumptions are unsafe on SH.

## `sources/binutils-gdb/include/elf/sparc.h`
- Purpose: SPARC ELF ABI header defining `e_flags` extension/model bits, ordered section semantics, register symbol type, a large relocation table from classic SPARC through v9/TLS, and SPARC-specific object-attribute tags/hwcap bitmasks.
- Important symbols: `ELF64_R_TYPE_DATA/ID/INFO` are custom relocation-packing macros; `DT_SPARC_REGISTER` and the `ELF_SPARC_HWCAP*` / `HWCAP2*` bitfields expose loader-visible capability metadata.
- Risks/study notes: Conditional exclusion of some old reloc numbers via `SPARC64_OLD_RELOCS` means build configuration changes visible symbol tables. The hwcap commentary documents a Solaris/GNU divergence; consumers must not assume one-to-one equivalence with Solaris capability bits.

## `sources/binutils-gdb/include/elf/spu.h`
- Purpose: SPU relocation enum plus SPU-specific program-header extensions and plugin-note naming constants.
- Important symbols: `PF_OVERLAY` marks overlay PT_LOAD segments; `PT_SPU_INFO`, `SPU_PLUGIN_NAME`, and `.note.spu_name` define extra metadata channels.
- Risks/study notes: The comment says `elf32-spu.c` depends on relocation numbers being consecutive, so ordinal continuity matters here. Overlay semantics are encoded at the program-header level, not just via sections.

## `sources/binutils-gdb/include/elf/tic6x-attrs.h`
- Purpose: Data-only attribute-tag list for TI C6X. It requires the includer to define a `TAG(name, value)` macro first.
- Integration role: This is intentionally a reusable include fragment, not a standalone header; `tic6x.h` expands it into an enum.
- Risks/study notes: Because meaning depends on caller-provided `TAG`, accidental direct inclusion would do nothing useful. Tag numbers are ABI surface for attribute sections.

## `sources/binutils-gdb/include/elf/tic6x.h`
- Purpose: TI C6X ELF ABI header with relocations, processor-specific section/program/dynamic types, DSBT-related tags, build-attribute enums, ISA values, and unwind section names.
- Important config: `EF_C6000_REL`, `SHT_C6000_*`, `DT_C6000_DSBT_*`, `PT_C6000_PHATTR`, `PHA_*`, and the attribute enum built from `tic6x-attrs.h` define both binary format and runtime-linker contracts.
- Risks/study notes: Relocation numbers `253-255` are reserved for special linker/compiler markers (`ALIGN`, `FPHEAD`, `NOCMP`). The header mixes ABI-standard and explicitly undocumented tags, so backends must preserve them even if semantics are incomplete.

## `sources/binutils-gdb/include/elf/tilegx.h`
- Purpose: TILE-Gx relocation namespace covering standard absolute/PC-relative forms, multi-halfword immediate encodings, GOT/PLT, TLS, branch offsets, and GNU vtable relocs.
- Integration role: Relocation naming mirrors instruction field placement (`IMM16_X0_HW1_LAST_PCREL`, etc.), so this header is tightly coupled to instruction encoding and linker fixup logic.
- Risks/study notes: The namespace is large and highly structured; off-by-one or wrong-field bugs are easy because many names differ only by slot/halfword/finality. Several ranges are intentionally undefined, so code should not assume dense sequences.

## `sources/binutils-gdb/include/elf/tilepro.h`
- Purpose: TILEPro analogue of `tilegx.h`, with standard relocs, split immediates, GOT/PLT, TLS, and GNU vtable extensions.
- Important symbols: The relocation family distinguishes field position (`X0/X1/Y0/Y1`), value interpretation (`LO/HI/HA`), and addressing model (`PCREL`, `GOT`, `TLS_*`).
- Risks/study notes: As with TILE-Gx, relocation names encode instruction slotting details; treating them as mere arithmetic variants would be wrong. Undefined gaps imply long-term ABI preservation around reserved numbers.

## `sources/binutils-gdb/include/elf/v850.h`
- Purpose: Broad V850/RH850 header with architecture flags, symbol `st_other` bits, multiple relocation namespaces (`v850_reloc_type` and `v800_reloc_type`), processor-specific section indices/types/flags, Renesas note formats, and RH850 ABI flags.
- Important config: `EF_V850_ARCH`, `V850_OTHER_*`, `SHN_V850_*COMMON`, `SHT_V850_*COMMON`, `SHF_V850_*REL`, `SHT_RENESAS_INFO`, and `enum v850_notes` show this header spans relocations, storage models, and vendor note metadata.
- Risks/study notes: This is effectively two related ABIs plus vendor extensions in one file. The note-section protocol is spelled out structurally in comments, so layout/size constants like `SIZEOF_V850_NOTE` are format-critical.

## `sources/binutils-gdb/include/elf/vax.h`
- Purpose: VAX relocation definitions plus a few `e_flags` bits for non-PIC and floating-point instruction usage.
- Integration role: Small but complete ABI numbering source for VAX ELF.
- Risks/study notes: Only a subset of GOT/PLT-style relocs is present compared with larger ELF targets, so generic relocation assumptions from other architectures will not transfer cleanly.

## `sources/binutils-gdb/include/elf/visium.h`
- Purpose: Visium ABI header with simple absolute/PC-relative/high-low/immediate relocations and architecture bits in `e_flags`.
- Important config: `EF_VISIUM_ARCH_*` is a bitset rather than a single enumerated machine selector.
- Risks/study notes: GNU vtable relocs live at high numbers (`200+`), leaving a sparse namespace. Architecture flags appear combinable, so link compatibility checks should mask bits, not compare one constant.

## `sources/binutils-gdb/include/elf/vxworks.h`
- Purpose: Tiny VxWorks extension header defining dynamic tags for TLS data/vars start, size, and alignment.
- Integration role: Supplements generic ELF headers for VxWorks runtime loader interactions.
- Risks/study notes: No relocations or guards beyond TLS metadata are present here; this is a format-extension fragment, not a full target ABI header.

## `sources/binutils-gdb/include/elf/wasm32.h`
- Purpose: Minimal WebAssembly-target ELF relocation header with only `R_WASM32_NONE` and `R_WASM32_32`.
- Important mechanics: `END_RELOC_NUMBERS (R_WASM32_max = 1)` explicitly assigns the end symbol rather than relying on macro auto-increment.
- Risks/study notes: The explicit sentinel assignment is a good example of working around `reloc-macros.h` end-value rules. The visible ABI surface is intentionally tiny, so any richer wasm relocation model is outside this header.
