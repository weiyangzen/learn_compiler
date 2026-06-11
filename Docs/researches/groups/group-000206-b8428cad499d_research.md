## `sources/binutils-gdb/gas/config/tc-xtensa.h`
Xtensa GAS backend interface header: it defines the relaxation state machine (`enum xtensa_relax_statesE`), per-fragment/per-fix/per-symbol metadata (`xtensa_frag_type`, `xtensa_fix_data`, `xtensa_symfield_type`, `xtensa_segment_info`), and the macro bridge from generic GAS hooks into `tc-xtensa.c`. Key dependencies are `xtensa-isa.h`, `xtensa-dynconfig.h`, ELF-only GAS/BFD types, and post-relax section renumbering via `bfd_map_over_sections`. Main risks are the dense multi-pass state encoding, `fr_var` dual use for growth vs. profile-like float data, many fixed-size arrays keyed by `MAX_SLOTS`, and cross-pass invariants that are only documented in comments; study this alongside `tc-xtensa.c` and literal/relaxation code.

## `sources/binutils-gdb/gas/config/tc-z80.c`
This is the full Z80-family assembler backend: option parsing, CPU/extension policy (`ins_ok`, `ins_err`, `cpu_mode`, `sdcc_compat`), register and condition parsing, instruction selection/encoding (`instab` plus many `emit_*` helpers), pseudo-ops, reloc/fixup emission, custom float encoders, and DWARF hooks. It depends on GAS core parsing APIs, `elf/z80.h` relocations, BFD machine ids, and DWARF helpers; integration is through `md_begin`, `md_assemble`, `md_apply_fix`, `tc_gen_reloc`, and the pseudo-op table. Main risks are the large amount of mutable global parse state, direct line rewriting in `z80_start_line_hook`, duplicated range enforcement across emit/apply stages, and a visibly suspicious `get_str_to_float` decision chain whose `strcasecmp(...) != 0` tests appear inverted for `half`/`single`/`double`; study it by following `parse_exp*` -> `emit_*` -> relocation application.

## `sources/binutils-gdb/gas/config/tc-z80.h`
Header glue for the Z80 backend: it selects `bfd_arch_z80`, default ELF format outside COFF, little-endian byte emission, custom expression initialization with backend-owned `X_md`, Z80-specific line hooks/fixup creation, local-label policy, colonless-label runtime hook, and DWARF/CFI integration. It depends on generic GAS hook macros and on implementations in `tc-z80.c`. Risk is mostly semantic: many generic behaviors are overridden by macros, so parser/reloc behavior is controlled indirectly and can be easy to miss when debugging backend issues.

## `sources/binutils-gdb/gas/config/tc-z8k.c`
This is the Z8000 assembler backend, covering segmented vs. unsegmented mode selection, pseudo-ops, operand parsing (`parse_reg`, `get_operand(s)`), opcode variant matching against `opcodes/z8k-opc.h`, nibble-level instruction construction, reloc creation, and fixup application. It depends on GAS core, the generated/static opcode table in `z8k-opc.h`, and BFD relocation codes; generic integration is through `md_begin`, `md_assemble`, `md_parse_option`, `md_apply_fix`, and `tc_gen_reloc`. Main risks are heavy global scratch state (`da_operand`, `imm_operand`, `reg[]`, condition/control/flag globals), aborting unimplemented relax hooks, and the nontrivial nibble encoding path in `build_bytes`, which is the critical study point.

## `sources/binutils-gdb/gas/config/tc-z8k.h`
Minimal target header for Z8000 GAS: big-endian target, `coff-z8k` object format, no adjustable fixups, a listing banner, and no custom operand hook logic. It exists mainly to bind generic GAS to `tc-z8k.c`. The risk is that very little is explicit here, so most semantics live in source rather than config; `RELOC_32 1234` also looks like a local compatibility placeholder rather than a real relocation definition.

## `sources/binutils-gdb/gas/config/te-386bsd.h`
Tiny target-environment header for 386BSD: it defines `TE_386BSD` and pulls in `obj-format.h`. Its role is purely preprocessor selection for generic code paths keyed on the environment. No executable logic is visible here; any behavior depends on `TE_386BSD` checks elsewhere.

## `sources/binutils-gdb/gas/config/te-aix.h`
AIX environment selector: `TE_AIX` plus `obj-format.h`. This is configuration-only glue for platform-specific conditionals in other GAS code. Study value is mainly to find where `TE_AIX` alters assembler behavior.

## `sources/binutils-gdb/gas/config/te-aix5.h`
AIX5 environment selector: `TE_AIX5` plus `obj-format.h`. Like `te-aix.h`, it contributes only compile-time environment tagging. Risk is hidden coupling to external `#ifdef TE_AIX5` logic.

## `sources/binutils-gdb/gas/config/te-armeabi.h`
ARM EABI environment config: defaults to `FPU_ARCH_SOFTVFP`, sets `EF_ARM_EABI_VER5`, enables dollar and forward/backward local labels, then includes `obj-format.h`. Its integration role is to set baseline ARM object attributes and lexical policy before backend code compiles. Risk is policy-level: wrong defaults here would silently change ABI/FPU tagging in produced objects.

## `sources/binutils-gdb/gas/config/te-armfbsdeabi.h`
FreeBSD ARM EABI environment: it layers `EABI_DEFAULT EF_ARM_EABI_VER5` on top of `te-freebsd.h`. The real behavior comes from inherited FreeBSD environment choices plus this EABI tag. Risk is mostly inherited and indirect.

## `sources/binutils-gdb/gas/config/te-armfbsdvfp.h`
FreeBSD ARM soft-VFP environment: it includes `te-armfbsdeabi.h` and sets `FPU_DEFAULT FPU_ARCH_SOFTVFP`. Purpose is to refine ARM/FreeBSD defaults without new logic. Important dependency is the include chain; study it as a composed config layer.

## `sources/binutils-gdb/gas/config/te-armlinuxeabi.h`
Linux ARM EABI environment: it includes `te-linux.h`, then sets `FPU_DEFAULT FPU_ARCH_SOFTVFP` and `EABI_DEFAULT EF_ARM_EABI_VER5`. Its role is the Linux analogue of `te-armeabi.h`. Main study point is how environment headers compose Linux lexical defaults with ARM ABI defaults.

## `sources/binutils-gdb/gas/config/te-csky_abiv1.h`
C-SKY ABI selector for bare-metal builds: it includes `obj-format.h` and defines `_CSKY_ABI 1`. The notable detail is the comment mismatch, which says “ABIV2 bare-metal targets” despite the filename/macro selecting ABI v1. That mismatch is a documentation risk when tracing ABI-dependent code paths.

## `sources/binutils-gdb/gas/config/te-csky_abiv1_linux.h`
C-SKY ABIV1 Linux environment: `obj-format.h` plus `_CSKY_ABI 1`. It is a pure compile-time selector with no runtime logic visible. Study it only as an input to `#if _CSKY_ABI` branches elsewhere.

## `sources/binutils-gdb/gas/config/te-csky_abiv2.h`
C-SKY ABIV2 bare-metal environment: defines `INCLUDE_BRANCH_STUB`, includes `obj-format.h`, and sets `_CSKY_ABI 2`. This is slightly more consequential than the v1 headers because branch-stub inclusion can affect long-branch handling and emitted helper code. Risk is hidden feature activation via a simple macro.

## `sources/binutils-gdb/gas/config/te-csky_abiv2_linux.h`
C-SKY ABIV2 Linux environment: `obj-format.h` plus `_CSKY_ABI 2`. It is configuration-only, with ABI selection delegated to later conditional code. No direct logic is visible.

## `sources/binutils-gdb/gas/config/te-dragonfly.h`
DragonFlyBSD environment header: `TE_DragonFly`, dollar/fb local labels, and `obj-format.h`. The comment explains the real purpose: elsewhere, `TE_DragonFly` suppresses `/` as a comment character to avoid conflicts with kernel code using division syntax. Risk is lexical rather than binary.

## `sources/binutils-gdb/gas/config/te-freebsd.h`
FreeBSD environment header: `TE_FreeBSD`, dollar/fb local labels, and `obj-format.h`. Like DragonFlyBSD, its hidden integration role is lexer/comment behavior selection in generic code. No local implementation exists here.

## `sources/binutils-gdb/gas/config/te-generic.h`
Generic fallback environment template: it enables dollar/fb local labels and includes either `OBJ_HEADER` or `obj-format.h`. Its purpose is to give unknown or default targets a usable baseline. Risk is broad blast radius: many targets inherit this, so changes here can affect unrelated ports.

## `sources/binutils-gdb/gas/config/te-gnu.h`
GNU environment selector: `TE_GNU`, `LOCAL_LABELS_FB`, and `obj-format.h`. This is a very small configuration surface used by generic conditionals elsewhere. No direct assembler logic is present.

## `sources/binutils-gdb/gas/config/te-go32.h`
GO32/DJGPP-style environment: `TE_GO32`, local labels, `USE_ALIGN_PTWO`, `COFF_LONG_SECTION_NAMES`, and `obj-format.h`. Important behavior is that `.align` is interpreted as a power-of-two exponent rather than byte count. Risk is semantic surprise in assembly source compatibility.

## `sources/binutils-gdb/gas/config/te-haiku.h`
Haiku environment header: `TE_Haiku`, local labels, and `obj-format.h`. As the comment notes, its main role is to suppress `/` as a comment character through environment-conditioned generic code. No local implementation logic exists.

## `sources/binutils-gdb/gas/config/te-hppa.h`
PA-RISC environment config: `LABELS_WITHOUT_COLONS 1` plus `obj-format.h`. The significant behavior is syntax-related: suffix-like labels need not end with `:`. Risk is parser ambiguity, not encoding logic.

## `sources/binutils-gdb/gas/config/te-hppa64.h`
64-bit PA-RISC environment: `TARGET_ARCH_SIZE 64`, `LABELS_WITHOUT_COLONS 1`, and `obj-format.h`. It extends `te-hppa` behavior with an architecture-width default. The main effect is through generic code consulting target size and colonless-label policy.

## `sources/binutils-gdb/gas/config/te-hppalinux64.h`
Linux 64-bit PA-RISC environment: `TE_LINUX`, `TARGET_ARCH_SIZE 64`, `LOCAL_LABELS_FB`, and `obj-format.h`. This is a composition header combining Linux defaults with 64-bit HPPA settings. No local logic is visible.

## `sources/binutils-gdb/gas/config/te-hpux.h`
HP-UX environment selector: `TE_HPUX`, `LOCAL_LABELS_FB`, and `obj-format.h`. It exists to drive later `#ifdef TE_HPUX` behavior. The file itself is configuration-only.

## `sources/binutils-gdb/gas/config/te-interix.h`
Interix/PE dynamic-linking environment: defines `TE_PE_DYN`, `TE_PE`, relaxed identifier lexing for `@` and `?`, `COFF_LONG_SECTION_NAMES`, `__GLOBAL_OFFSET_TABLE_`, and local-label defaults. This is a more substantive env header because it changes tokenization rules and names expected by later PE code. Risk is lexical incompatibility with non-Interix sources and hidden dependence on PE-specific COFF handling.

## `sources/binutils-gdb/gas/config/te-irix.h`
IRIX environment header: `TE_IRIX 1` and inclusion of `OBJ_HEADER` or `obj-format.h`. It is a target tag plus object-format indirection. No direct behavior is implemented here.

## `sources/binutils-gdb/gas/config/te-linux.h`
Linux environment selector: `TE_LINUX`, `LOCAL_LABELS_FB`, and `obj-format.h`. This is a minimal base header used by more specialized Linux variants. All interesting behavior lives in code that tests `TE_LINUX`.

## `sources/binutils-gdb/gas/config/te-lynx.h`
LynxOS environment header: `TE_LYNX`, `obj-format.h`, and conditional `LOCAL_LABELS_FB`. It is a lightweight environment tag with one lexical default. No executable logic is present.

## `sources/binutils-gdb/gas/config/te-macos.h`
PowerMac/MacOS environment selector: `TE_POWERMAC`, dollar/fb local labels, and `obj-format.h`. Despite the filename, the visible concern is generic local-label support rather than Mach-O details. Study value is mainly in where `TE_POWERMAC` is consumed.

## `sources/binutils-gdb/gas/config/te-nbsd.h`
NetBSD environment header: `TE_NetBSD`, `LOCAL_LABELS_FB`, and `obj-format.h`. This is another small platform tag used by generic conditionals. No standalone logic is here.

## `sources/binutils-gdb/gas/config/te-nbsd532.h`
NetBSD/ns32k a.out environment: hardwires `TARGET_FORMAT "a.out-ns32k-netbsd"`, includes `obj-format.h`, and defines `NS32532` and `NS32381`. Its role is more architecture-specific than most `te-*` headers because it fixes both object format and ISA-related feature macros. Risk is that these macros may collide with other ns32k consumers, as the comment notes.

## `sources/binutils-gdb/gas/config/te-pc532mach.h`
Mach/pc532 ns32k environment: hardwires `TARGET_FORMAT "a.out-pc532-mach"` and defines `NS32532` and `NS32381`. It parallels `te-nbsd532.h` for a different OS target. The main study point is how these fixed format/ISA macros steer ns32k backend behavior.

## `sources/binutils-gdb/gas/config/te-pe.h`
Base PE environment header: defines `TE_PE`, allows `@` inside labels via `LEX_AT`, enables `COFF_LONG_SECTION_NAMES`, and includes `obj-format.h`. This is a core Windows/COFF lexical and object-format selector. Risk is tokenizer behavior changing symbol recognition in subtle ways.

## `sources/binutils-gdb/gas/config/te-pep.h`
PE+ x86-64 style environment: `TE_PEP`, `COFF_WITH_pex64`, plus the base PE lexical/section-name behavior. Its role is to select the 64-bit PE COFF flavor. Study note: compare with `te-pepaarch64.h` for architecture-specific COFF flavor selection.

## `sources/binutils-gdb/gas/config/te-pepaarch64.h`
PE+ AArch64 environment: `TE_PEP`, `COFF_WITH_peAArch64`, base PE lexical rules, and long COFF section names. It is the AArch64 variant of `te-pep.h`. The important detail is the specific COFF backend selector macro.

## `sources/binutils-gdb/gas/config/te-solaris.h`
Solaris environment header: `TE_SOLARIS`, local labels, `obj-format.h`, and a nontrivial `DWARF2_EH_FRAME_READ_ONLY` policy that depends on `TC_SPARC` or 64-bit x86 vs. 32-bit behavior. Its integration role is linker-compatibility for `.eh_frame` section flags. Risk is high leverage: a wrong flag choice can break unwind/linker behavior even though the file is “just config”.

## `sources/binutils-gdb/gas/config/te-tmips.h`
Traditional MIPS environment: `TE_TMIPS`, dollar/fb local labels, and inclusion of `OBJ_HEADER` or `obj-format.h`. It is effectively a generic environment with an extra target tag for old MIPS systems. No local assembler logic is implemented.

## `sources/binutils-gdb/gas/config/te-uclinux.h`
uClinux environment header: defines `TE_UCLINUX` and then includes `te-generic.h`. Its behavior is inherited rather than defined locally. Risk is that changes in generic defaults automatically affect this environment.

## `sources/binutils-gdb/gas/config/te-vms.c`
VMS utility implementation for DWARF file metadata: native VMS builds use RMS/QIO APIs to extract creation time, record format, size, and version, while non-VMS builds synthesize VMS timestamps from `stat(2)` and local timezone data. Important exported functions are `vms_dwarf2_file_time_name`, `vms_dwarf2_file_size_name`, and `vms_dwarf2_file_name`; they integrate through `te-vms.h` macros into generic DWARF emission. Risks are static/global buffers, path conversion complexity, approximate version/timestamp emulation on non-VMS hosts, and dependency on platform-specific struct members like `st_mtim` and `tm_gmtoff`.

## `sources/binutils-gdb/gas/config/te-vms.h`
VMS environment header: `TE_VMS`, `obj-format.h`, declarations for the metadata helpers in `te-vms.c`, and DWARF2 override macros for directory separator, file time, file size, and versioned file names. It is the integration point that makes generic debug emission VMS-aware. Risk is debugger/toolchain coupling: incorrect metadata semantics here affect debug consumers rather than assembly parsing.

## `sources/binutils-gdb/gas/config/te-vxworks.h`
VxWorks environment selector: `TE_VXWORKS`, dollar/fb local labels, and `OBJ_HEADER`/`obj-format.h` inclusion. It is a standard environment tag with generic local-label defaults. No executable logic is visible.

## `sources/binutils-gdb/gas/config/te-wince-pe.h`
Windows CE environment header: defines `TE_WINCE` and then reuses `te-pe.h`. Its role is to piggyback on PE object-format and lexer behavior while tagging WinCE specifically. Study it as a thin specialization layer only.

## `sources/binutils-gdb/gas/config/vax-inst.h`
VAX instruction parse-tree header: it defines operand and instruction structures (`struct vop`, `struct vit`), operand/access/width metadata, synthetic-opcode flags, and branch/jump opcode constants used by VAX parsing/optimization code. It is source-structure glue rather than runtime logic, but it is ABI-relevant for any code sharing these parse nodes. Main risks are the dense encoding of semantics into small fields, use of raw source-span pointers in operands, and synthetic opcodes larger than the hardware opcode width.

## `sources/binutils-gdb/gas/config/xtensa-istack.h`
Xtensa instruction-stack header: it defines tokenized instruction objects (`TInsn`), a bounded instruction stack (`IStack`), and bundled VLIW instructions (`vliw_insn`) used before final encoding/relaxation. Important fields are `extra_arg`, `subtype`, `literal_space`, `literal_frag`, and per-slot buffers, which show that parsing, TLS handling, literal placement, and relaxation all share this structure. Risks are fixed-size limits (`MAX_ISTACK`, `MAX_INSN_ARGS`), multi-pass field ownership, and an implicit dependency on `enum xtensa_relax_statesE` that is not declared in this header itself, so include ordering matters.
