## `sources/binutils-gdb/gdb/features/i386/x32-core.xml`
Defines the `org.gnu.gdb.i386.core` feature for x32 targets: 64-bit x86 GPRs plus 32-bit `eflags`, segment registers, x87 stack registers, and x87 control/status words. Key schema items are the `i386_eflags` flag layout and use of named external types like `i387_ext`; this plugs into GDB’s XML target-description parser via `gdb-target.dtd`. Main risk/study point is ABI subtlety: x32 uses 64-bit registers but ILP32 user-space conventions, which this file does not encode directly, and the sparse/blank flag bits must stay aligned with consumer expectations.

## `sources/binutils-gdb/gdb/features/loongarch/base32.c`
Generated constructor `create_feature_loongarch_base32` builds the LoongArch base feature imperatively with `tdesc_create_feature`/`tdesc_create_reg`. Important details are sequential `regnum` assignment, pointer-typed registers (`r1`, `pc`, `badv` as code/data pointers), and inclusion of `orig_a0` for syscall-state exposure. It depends on `gdbsupport/tdesc.h` and is meant to be composed by a larger target-description builder; risk is reg-order drift if XML and generated C ever diverge, so edits should happen in `base32.xml`.

## `sources/binutils-gdb/gdb/features/loongarch/base32.xml`
Declarative LoongArch 32-bit core-register schema with `r0`-`r31`, `orig_a0`, `pc`, and `badv`. Pointer semantics are expressed through `code_ptr`/`data_ptr`, which affects how GDB prints and reasons about addresses. Integration is as a reusable included feature for LoongArch target descriptions; study note is that only architectural core state is present here, so FP/vector/extension state must come from sibling features.

## `sources/binutils-gdb/gdb/features/loongarch/base64.c`
Generated builder for the 64-bit LoongArch base feature, structurally identical to the 32-bit variant but with 64-bit register widths and `uint64` typing. It depends on `gdbsupport/tdesc.h` and returns the next free register number for chained feature composition. Risk is the same generated-code coupling: consumers depend on exact numbering and widths, so source-of-truth remains `base64.xml`.

## `sources/binutils-gdb/gdb/features/loongarch/base64.xml`
Declares the 64-bit LoongArch core register set with explicit pointer typing for `r1`, `r2`, `r3`, `r22`, `pc`, and `badv`. Its role is ABI-visible register layout for GDB remote descriptions and native target descriptions. Study note: `orig_a0` being 64-bit here indicates syscall restart/debug support on LP64 targets, while extension registers are intentionally split into separate features.

## `sources/binutils-gdb/gdb/features/loongarch/fpu.c`
Generated feature builder for LoongArch floating-point state. It creates union type `fputype` overlaying `ieee_single` and `ieee_double`, then emits `f0`-`f31`, eight `fcc*` condition-code registers, and `fcsr`. Dependencies are the tdesc type system plus predefined scalar FP types; risk is representational ambiguity because each 64-bit FP register can be viewed as single or double, so downstream pretty-printing and ABI rules must match that union model.

## `sources/binutils-gdb/gdb/features/loongarch/fpu.xml`
Schema for LoongArch FPU registers, centered on the `fputype` union and grouped under `float`. It integrates as the floating-point extension to the base core feature and exposes both data registers and FP condition/control state. Study note: there is no explicit vector aliasing here, so any LSX/LASX overlap must be handled by higher-level architecture logic rather than this XML alone.

## `sources/binutils-gdb/gdb/features/loongarch/lasx.c`
Generated builder for the LoongArch LASX vector extension. It creates several vector element views, a union `lasxv` aggregating float/int interpretations, and 32 `xr*` 256-bit registers. Dependencies are the tdesc vector/union constructors and predefined scalar types like `uint128`; risk is that semantic aliasing is rich but low-level, so any mismatch with actual architectural lane interpretation would surface as wrong debugger display rather than compile failure.

## `sources/binutils-gdb/gdb/features/loongarch/lasx.xml`
Declarative description of LASX 256-bit vector registers and their multiple typed views. The important configuration is the `lasxv` union, which lets GDB inspect the same raw register as packed floats, ints, or two 128-bit unsigned chunks. Integration role is optional ISA-extension state layered onto LoongArch targets; study note is that all 32 registers are same-sized and same-typed, making reg numbering/order the main compatibility constraint.

## `sources/binutils-gdb/gdb/features/loongarch/lbt.c`
Generated builder for LoongArch binary-translation-related state under feature `org.gnu.gdb.loongarch.lbt`. It registers four 64-bit scratch registers plus 32-bit `eflags` and `ftop`, suggesting emulation/compatibility bookkeeping rather than native core state. Integration depends on `gdbsupport/tdesc.h`; risk is semantic opacity because the file gives names and widths but not architectural behavior, so consumers must already understand the LBT extension.

## `sources/binutils-gdb/gdb/features/loongarch/lbt.xml`
Minimal schema for the LoongArch LBT extension: `scr0`-`scr3`, `eflags`, and `ftop`. It exists as a separate optional feature, keeping translation/emulation state isolated from the base register file. Study note: the reuse of x86-flavored names like `eflags`/`ftop` is notable and implies compatibility machinery; misinterpreting them as native LoongArch core state would be a debugger-modeling mistake.

## `sources/binutils-gdb/gdb/features/loongarch/lsx.c`
Generated builder for the LoongArch LSX vector extension. It creates 128-bit vector view types, union `lsxv`, and 32 `vr*` registers. Dependencies mirror LASX but with smaller vector shapes; main risk is that `uint128` is a direct union member rather than a vector, so tooling must handle both structured and raw views consistently.

## `sources/binutils-gdb/gdb/features/loongarch/lsx.xml`
Declarative LSX schema defining 128-bit vector register views and the `lsxv` union. It integrates as the narrower SIMD feature sibling to LASX. Study note: this file cleanly separates packed-type metadata from actual register declarations, making it the better source to inspect when validating debugger vector lane formatting.

## `sources/binutils-gdb/gdb/features/m68k-core.xml`
Simple ColdFire core-register feature: `d0`-`d7`, address registers `a0`-`a5`, `fp`, `sp`, plus `ps` and `pc`. It depends only on `gdb-target.dtd` and uses pointer typing for address-like registers. Risk/study point is that the feature name is `org.gnu.gdb.coldfire.core`, so this is a ColdFire-oriented subset rather than a full generic m68k architectural description.

## `sources/binutils-gdb/gdb/features/microblaze-core.xml`
Defines the MicroBlaze architectural core register schema with 32 GPRs, PC/status/exception registers, PVRs, and TLB-related registers. Important details are explicit `regnum="0"` on `r0` and `code_ptr` typing on `rpc`. It integrates as the main reusable XML fragment for MicroBlaze targets; study note is that the feature includes many system registers, so “core” here is broader than just user-visible GPR state.

## `sources/binutils-gdb/gdb/features/microblaze-linux.c`
Generated full target description initializer for Linux/MicroBlaze. It sets architecture via `bfd_scan_arch("MicroBlaze")`, OS ABI to Linux, then emits the full core feature with fixed register numbers into global `tdesc_microblaze_linux`. Risk is hard coupling between XML include graph and generated numbering; because Linux adds only OS metadata here, register content remains identical to the generic core schema.

## `sources/binutils-gdb/gdb/features/microblaze-linux.xml`
Top-level target description for Linux on MicroBlaze, specifying `<architecture>microblaze</architecture>`, `<osabi>GNU/Linux</osabi>`, and including `microblaze-core.xml`. Its role is composition rather than new register definition. Study note: because it only includes the core feature, Linux-specific state is represented via OS ABI tag, not extra registers.

## `sources/binutils-gdb/gdb/features/microblaze-stack-protect.xml`
Defines optional MicroBlaze stack-protection registers `rslr` and `rshr`. This is a tiny extension feature meant to be composed onto the base register set. Risk is compatibility: any target claiming this feature must ensure these registers follow the base numbering expected by generated composite descriptions.

## `sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.c`
Generated composite target description with base MicroBlaze core plus stack-protect feature. The critical integration detail is numbering continuity: stack-protect registers are emitted as `57` and `58` after the 57 core registers. Study note: unlike `microblaze-linux.c`, this file does not set architecture or OS ABI, so it is a plain feature composition rather than an OS-specific top-level description.

## `sources/binutils-gdb/gdb/features/microblaze-with-stack-protect.xml`
Composite XML target that includes `microblaze-core.xml` and `microblaze-stack-protect.xml`. Its purpose is to advertise an alternate MicroBlaze register file variant with extra protection registers. Main risk is assuming it implies Linux or another OS; the file is architecture-only.

## `sources/binutils-gdb/gdb/features/microblaze.c`
Generated generic MicroBlaze target description initializer without OS ABI metadata. It emits the same core registers as the Linux variant into `tdesc_microblaze`. Integration role is the non-OS-specific builtin description; study note is that all value types except pointers are plain `"int"`, so signedness/bit-interpretation is intentionally coarse.

## `sources/binutils-gdb/gdb/features/microblaze.xml`
Minimal top-level XML target for generic MicroBlaze, only including `microblaze-core.xml`. It exists so XML-driven and generated-C target descriptions share a single feature source. Risk is limited: any semantic differences between generic and Linux MicroBlaze must come from other layers, not this file.

## `sources/binutils-gdb/gdb/features/mips-cp0.xml`
Declares the MIPS CP0 subset exposed to GDB: `status`, `badvaddr`, and `cause` with fixed register numbers. It integrates as an included control-register feature in both generic and Linux target descriptions. Study note: the sparse numbering (`32`, `35`, `36`) is intentional and matches legacy register layouts.

## `sources/binutils-gdb/gdb/features/mips-cpu.xml`
Defines the 32-bit MIPS integer register file, including `r0`-`r31`, `lo`, `hi`, and `pc`, with hard-coded architectural numbering. Its role is the base CPU feature on which CP0/FPU/DSP/Linux layers are stacked. Risk is legacy compatibility pressure: numbering must not change because remote stubs and older tools depend on these positions.

## `sources/binutils-gdb/gdb/features/mips-dsp-linux.c`
Generated Linux/MIPS target description with CPU, CP0, FPU, DSP, and Linux restart register. Key symbols are `initialize_tdesc_mips_dsp_linux`, architecture/OSABI setup, and fixed regnums through `restart` at `79`. Study note: DSP registers are appended after FPU state, so extension presence materially changes later regnums; any mixed-feature consumer must select the matching description exactly.

## `sources/binutils-gdb/gdb/features/mips-dsp-linux.xml`
Top-level Linux MIPS target description composing CPU, CP0, FPU, DSP, and a Linux-only `restart` system register. It is the declarative source for the generated C initializer. Risk is that feature order determines implicit numbering for later included registers, so reordering includes would break ABI compatibility.

## `sources/binutils-gdb/gdb/features/mips-dsp.xml`
Schema for MIPS DSP extension state: extra HI/LO accumulators (`hi1`/`lo1`..`hi3`/`lo3`) plus `dspctl`. It is designed as an optional extension layered on the base MIPS register model. Study note: all regs are 32-bit here, so this file is the 32-bit DSP flavor; 64-bit counterparts live separately.

## `sources/binutils-gdb/gdb/features/mips-fpu.xml`
Defines the 32-bit MIPS floating-point register file as 32 `ieee_single` registers plus `fcsr` and `fir`. It integrates as the standard scalar FPU feature in 32-bit MIPS descriptions. Risk/study point: `fcsr`/`fir` have no explicit type beyond grouping, so tooling typically treats them as integer control words rather than FP values.

## `sources/binutils-gdb/gdb/features/mips-linux.c`
Generated Linux MIPS description with CPU, CP0, FPU, and Linux `restart`. It sets architecture `mips` and Linux OSABI, then builds features with fixed numbers ending in `restart` at `72`. Compared with the DSP variant, the absence of DSP means later register numbering differs, which is the main compatibility risk.

## `sources/binutils-gdb/gdb/features/mips-linux.xml`
Declarative Linux MIPS target with CPU, CP0, FPU, and Linux system feature. Its purpose is composing the common non-DSP MIPS/Linux register layout. Study note: the local Linux feature is inline rather than a separate XML include, which keeps the OS-specific addition visually obvious.

## `sources/binutils-gdb/gdb/features/mips64-cp0.xml`
64-bit version of the MIPS CP0 subset: `status`, `badvaddr`, and `cause` widened to 64 bits. It is reused by all 64-bit MIPS target descriptions. Risk is not numbering but width: consumers must not accidentally pair this with 32-bit CPU/FPU features.

## `sources/binutils-gdb/gdb/features/mips64-cpu.xml`
64-bit MIPS integer register schema, widening `r0`-`r31`, `lo`, `hi`, and `pc` to 64 bits while keeping familiar register numbering. It forms the base feature for 64-bit Linux and DSP descriptions. Study note: the architecture tag in higher-level XML still says `mips`, so width distinction comes entirely from the included feature set.

## `sources/binutils-gdb/gdb/features/mips64-dsp-linux.c`
Generated Linux MIPS64 description with CPU, CP0, double-precision FPU, 64-bit DSP accumulators, and Linux `restart`. Important quirks are 64-bit FP registers using `ieee_double`, 64-bit `restart`, but 32-bit `dspctl`. That mixed-width DSP control register is the main thing to remember when validating consumers or serializers.

## `sources/binutils-gdb/gdb/features/mips64-dsp-linux.xml`
Top-level Linux MIPS64 target description composing 64-bit CPU/CP0/FPU/DSP and Linux system state. It serves as the source for the corresponding generated C initializer. Study note: `restart` is 64-bit here, so Linux pseudo-register size follows the target word size.

## `sources/binutils-gdb/gdb/features/mips64-dsp.xml`
64-bit MIPS DSP extension schema: widened accumulator registers with a still-32-bit `dspctl`. Its role is optional accelerator state for MIPS64 targets. Risk is that mixed widths may be easy to normalize incorrectly in debugger frontends or remote stubs.

## `sources/binutils-gdb/gdb/features/mips64-fpu.xml`
Defines the 64-bit MIPS FPU as 32 `ieee_double` registers plus 64-bit `fcsr` and `fir`. It integrates into 64-bit MIPS target descriptions. Study note: widening control registers to 64 bits differs from many architectures and must match target-side register save layout exactly.

## `sources/binutils-gdb/gdb/features/mips64-linux.c`
Generated Linux MIPS64 target description without DSP. It sets architecture/OSABI and emits CPU, CP0, double FPU, then Linux `restart` at regnum `72`. Integration risk mirrors the 32-bit pair: selecting the wrong non-DSP vs DSP description shifts later register numbers.

## `sources/binutils-gdb/gdb/features/mips64-linux.xml`
Declarative Linux MIPS64 target definition using 64-bit CPU/CP0/FPU plus inline Linux feature. It is the clean non-DSP 64-bit baseline. Study note: there is no explicit endian or ABI distinction here; those concerns live outside this file.

## `sources/binutils-gdb/gdb/features/nds32-core.xml`
Defines the NDS32 core integer register set, including `r0`-`r27`, dedicated `fp`, `gp`, `lp`, `sp`, and `pc`. Pointer and code-pointer typing capture call/data roles for a few architecturally special registers. Integration is as the primary included feature for NDS32 targets; risk is low, but this “core” omits status/control registers, which are in a separate system feature.

## `sources/binutils-gdb/gdb/features/nds32-fpu.xml`
NDS32 floating-point feature consisting of 32 64-bit double registers `fd0`-`fd31`. It groups them under `float` but exposes no FP status/control register. Study note: the absence of FPSCR-like state suggests this is intentionally a minimal visible subset or that control state lives elsewhere not shown here.

## `sources/binutils-gdb/gdb/features/nds32-system.xml`
Small NDS32 system-register feature with `ir0`, `itb`, and `ifc_lp`. It layers privileged or control-oriented state onto the base/core+FPU model. Risk is semantic opacity: names are architecture-specific and the file gives no further typing or flag structure, so debugging meaning depends on external architecture knowledge.

## `sources/binutils-gdb/gdb/features/nds32.c`
Generated full NDS32 target description initializer. It sets architecture with `bfd_scan_arch("n1")`, then emits core, FPU, and system features into `tdesc_nds32` with contiguous numbering. Study note: the architecture string differs from the XML’s `<architecture>nds32</architecture>`, so alias handling in BFD/GDB is an integration point worth remembering.

## `sources/binutils-gdb/gdb/features/nds32.xml`
Top-level NDS32 XML target description including core, FPU, and system features. Its purpose is straightforward composition of the architecture’s visible register groups. Risk/study point: because all three subfeatures are always included here, any reduced-profile NDS32 target would need a separate description.

## `sources/binutils-gdb/gdb/features/or1k-core.xml`
OpenRISC 1000 core feature `org.gnu.gdb.or1k.group0` with 32 GPRs, `ppc`, `npc`, and status register `sr`. The important schema element is `sr_flags`, a 32-bit flag layout with named bits and a `CID` bitfield. It integrates as the entire visible architectural state for OR1K target descriptions; risk is that status semantics are encoded only partly, so reserved/unspecified bits must be preserved elsewhere.

## `sources/binutils-gdb/gdb/features/or1k-linux.c`
Generated Linux OR1K target description. It sets architecture `or1k`, Linux OSABI, constructs the `sr_flags` type with both one-bit flags and a `CID` bitfield, then emits registers ending at `sr`. Study note: despite the filename, there are no Linux-only extra registers; Linux affects only OSABI metadata.

## `sources/binutils-gdb/gdb/features/or1k-linux.xml`
Top-level Linux OR1K target description that includes only `or1k-core.xml` while tagging architecture and OSABI. Its role is to distinguish Linux from bare-metal OR1K without changing the register file. Risk is therefore selection ambiguity rather than register-layout ambiguity.

## `sources/binutils-gdb/gdb/features/or1k.c`
Generated generic OR1K target description without OS ABI tagging. It mirrors the Linux builder except for the missing `set_tdesc_osabi` call. Study note: because the feature set is identical to Linux, frontends relying solely on register descriptions cannot distinguish bare-metal and Linux OR1K targets.

## `sources/binutils-gdb/gdb/features/or1k.xml`
Minimal generic OR1K top-level XML target including `or1k-core.xml`. It is the declarative counterpart to `or1k.c`. The main thing to remember is that OS-specific behavior is entirely outside this file.

## `sources/binutils-gdb/gdb/features/riscv/32bit-cpu.c`
Generated builder for the RV32 integer register file. It emits the standard RISC-V ABI names in architectural order plus `pc`, using sequential `regnum++`. Integration relies on being composed with optional FPU/features; risk is that although the XML says register numbers are hard-coded for compatibility, this function depends on caller-supplied initial `regnum`, so the caller must start at zero.

## `sources/binutils-gdb/gdb/features/riscv/32bit-cpu.xml`
Declarative RV32 CPU feature with ABI register names and 32-bit widths. The file explicitly documents hard-coded numbering for backward compatibility, which is the key configuration constraint. Study note: `fp` is used as the architectural alias in place of `s0`, matching debugger/user ABI expectations rather than raw ISA naming.

## `sources/binutils-gdb/gdb/features/riscv/32bit-fpu.c`
Generated RV32 FPU builder. It deliberately resets `regnum` to `33` before emitting FP registers and to `68` before `fcsr`, enforcing legacy numbering independent of caller state. That hard reset is the main integration detail and risk: it assumes the integer feature occupied exactly `0`-`32`.

## `sources/binutils-gdb/gdb/features/riscv/32bit-fpu.xml`
RV32 floating-point feature using 32-bit `ieee_single` registers and 32-bit `fcsr`. It exists as an optional extension on top of the RV32 CPU feature. Study note: explicit `regnum="33"` on `ft0` and `68` on `fcsr` anchor legacy numbering while intermediates are implied by order.

## `sources/binutils-gdb/gdb/features/riscv/64bit-cpu.c`
Generated builder for RV64 integer registers. It mirrors the RV32 version but widens all integer and pointer registers to 64 bits. Integration is as the base feature for RV64 target descriptions; risk is minimal beyond preserving the expected register ordering.

## `sources/binutils-gdb/gdb/features/riscv/64bit-cpu.xml`
Declarative RV64 CPU register schema with hard-coded legacy numbering and 64-bit widths. It provides debugger-visible ABI naming for the canonical integer register file. Study note: the same ABI-name choice (`fp` instead of `s0`) appears here, reinforcing that these descriptions optimize for user-facing debugger semantics.

## `sources/binutils-gdb/gdb/features/riscv/64bit-fpu.c`
Generated RV64 FPU builder. It defines union `riscv_double` to view each 64-bit FP register as either single or double, hard-resets numbering to `33`, and emits a 32-bit `fcsr` at `68`. Main risk is that the union models NaN-boxing/overlaid views only structurally; actual architectural interpretation still depends on higher-level RISC-V FP rules.

## `sources/binutils-gdb/gdb/features/riscv/64bit-fpu.xml`
Declarative RV64 FPU feature with `riscv_double` union and 32 FP registers plus `fcsr`. It is the schema source for the generated C builder and supports both single- and double-precision interpretation of 64-bit FP storage. Study note: `fcsr` stays 32-bit even on RV64, which is easy to mishandle when building generic register-size tables.

## `sources/binutils-gdb/gdb/features/riscv/rv32e-xregs.c`
Generated builder for RV32E’s reduced integer register file. It emits only the 16 architectural integer registers used by the E profile plus `pc`. Integration role is a compact alternative CPU feature for embedded targets; risk is that it reuses the feature name `org.gnu.gdb.riscv.cpu`, so the surrounding target description must disambiguate by context, not feature name alone.

## `sources/binutils-gdb/gdb/features/riscv/rv32e-xregs.xml`
Declarative RV32E register schema with reduced GPR count and legacy numbering starting at zero. It is the XML source for the reduced-profile RISC-V integer register file. Study note: because absent registers are simply omitted, any generic code assuming 32 GPRs from the feature name would break.

## `sources/binutils-gdb/gdb/features/rs6000/power-altivec.xml`
Defines POWER/PowerPC AltiVec state: typed vector aliases, `vec128` union, 32 `vr*` registers, `vscr`, and `vrsave`. It integrates as the vector extension layered atop core/FPU features. Risk/study point: the union intentionally exposes raw `uint128` and typed lane views, so debugger formatting must preserve exact underlying bytes across reinterpretations.

## `sources/binutils-gdb/gdb/features/rs6000/power-core.xml`
32-bit POWER core register schema with 32 GPRs and control registers `pc`, `msr`, `cr`, `lr`, `ctr`, `xer`. Important configuration is `pc` fixed at regnum `64`, matching classic GDB PowerPC layouts. It is the foundational include for many rs6000 descriptions; study note is that all GPRs are `uint32`, leaving signedness to higher-level expression semantics.

## `sources/binutils-gdb/gdb/features/rs6000/power-dscr.xml`
Single-register feature for the 64-bit POWER Data Stream Control Register `dscr`. It is an optional architectural add-on, likely enabled only on newer POWER generations. Risk is low; the main note is that it cleanly isolates one SPR instead of folding it into large monolithic core descriptions.

## `sources/binutils-gdb/gdb/features/rs6000/power-ebb.xml`
Three-register feature for POWER8 Event-Based Branching state: `bescr`, `ebbhr`, `ebbrr`. All are marked `save-restore="no"`, signaling debugger/remote protocol consumers that these are not ordinary callee-save/restore registers. Study note: that attribute is the key semantic content here.

## `sources/binutils-gdb/gdb/features/rs6000/power-fpu-isa205.xml`
POWER FPU schema variant with 64-bit `fpscr`, unlike the older/common `power-fpu.xml` 32-bit version. It otherwise exposes the standard 32 double registers. Integration role is ISA-2.05-specific modeling; the main risk is accidentally mixing this with descriptions expecting 32-bit `fpscr`.

## `sources/binutils-gdb/gdb/features/rs6000/power-fpu.xml`
Standard POWER floating-point feature: 32 double registers and 32-bit `fpscr`. It is the common include across many 32-bit and older POWER target descriptions. Study note: the alternate ISA-2.05 version exists solely because `fpscr` width differs, so that width is the main comparison point.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-altivec.xml`
Checkpointed AltiVec registers for POWER8 Hardware Transactional Memory: `cvr0`-`cvr31`, `cvscr`, `cvrsave`, all `save-restore="no"`. It mirrors the normal AltiVec type structure but models transaction checkpoint state rather than live vector state. Risk is duplication/alias confusion with non-HTM vector regs; names and `save-restore` are the crucial differentiators.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-core.xml`
Checkpointed POWER core condition/control state for HTM in 32-bit-width style: `cr0`-`cr31`, `ccr`, `cxer`, `clr`, `cctr`. It supplements checkpointed GPR/FPR state elsewhere. Study note: despite the `cr*` naming, these are separate saved values, not the live `cr` register fields from the normal core feature.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-dscr.xml`
Single checkpointed HTM copy of `dscr` as `cdscr`, marked `save-restore="no"`. It layers HTM checkpoint metadata onto POWER targets that already expose DSCR. Main note is naming convention: HTM checkpoint copies are consistently prefixed with `c`.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-fpu.xml`
Checkpointed FP state for HTM: `cf0`-`cf31` and `cfpscr`, all non-save-restore. It mirrors normal FPU state but as transaction checkpoints. Risk is that `cfpscr` is 64-bit `uint64`, so users comparing it with standard `fpscr` must account for width differences.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-ppr.xml`
Defines checkpointed Program Priority Register `cppr` for HTM. It is a tiny optional feature in the broader POWER8 HTM register set. Study note: this follows the same checkpoint-prefix convention as other HTM features.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-spr.xml`
HTM transactional-status SPR feature with `tfhar`, `texasr`, and `tfiar`, all non-save-restore. These are specialized POWER8 transaction status registers, not general core state. Risk/study point: their debugging value is high but semantic meaning is entirely architecture-specific, so register presence alone is not self-explanatory.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-tar.xml`
Checkpointed Target Address Register `ctar` for HTM. It exists as a one-register feature so target descriptions can opt into exactly the HTM state they support. Main note is consistency with other checkpointed POWER extension features.

## `sources/binutils-gdb/gdb/features/rs6000/power-htm-vsx.xml`
Checkpointed upper VSX halves `cvs0h`-`cvs31h` for HTM, all 64-bit and non-save-restore. It models the non-overlapping VSX upper halves corresponding to live `power-vsx.xml` state. Risk is pairing: debugger code must combine these with checkpointed FPR/VMX state, not live registers.

## `sources/binutils-gdb/gdb/features/rs6000/power-linux-pmu.xml`
Subset of Linux-exposed POWER8 PMU registers: `mmcr0`, `mmcr2`, `siar`, `sdar`, `sier`, all marked non-save-restore. It is Linux-specific performance-monitor state rather than general architectural core state. Study note: the comment explicitly says this is only a subset of the ISA PMU model.

## `sources/binutils-gdb/gdb/features/rs6000/power-linux.xml`
Linux-only POWER pseudo/system registers `orig_r3` and `trap` for 32-bit targets. It integrates into Linux-flavored PowerPC descriptions such as `powerpc-32l.xml`. Risk is size sensitivity: the 64-bit Linux variant is separate, so width must track word size.

## `sources/binutils-gdb/gdb/features/rs6000/power-oea.xml`
Large feature for Operating Environment Architecture registers: segment registers, BATs, SDR1, ASR, DAR/DSISR, SPRGs, SRRs, timebase, DEC, DABR, EAR. It is the major privileged-state extension reused by many embedded/classic PowerPC descriptions. Study note: this feature mixes 32-bit and 64-bit registers and uses historical feature name `OEA` rather than the newer `org.gnu.gdb.*` namespace.

## `sources/binutils-gdb/gdb/features/rs6000/power-ppr.xml`
Single-register feature for live POWER Program Priority Register `ppr`. It is optional modern POWER state, separated from the base core for composability. Risk is straightforward: must not be confused with checkpointed `cppr`.

## `sources/binutils-gdb/gdb/features/rs6000/power-spe.xml`
POWER SPE extension feature: high halves `ev0h`-`ev31h`, 64-bit accumulator `acc`, and `spefscr`. It models the SPE overlay on top of GPR state for e500-style processors. Study note: fixed numbering starts at `32`, overlapping the space where FPRs live in non-SPE models, so description selection is critical.

## `sources/binutils-gdb/gdb/features/rs6000/power-tar.xml`
Single-register feature for the live POWER8 Target Address Register `tar`. It is an optional add-on kept separate for modular target-description assembly. The main study note is the symmetry with checkpointed `ctar`.

## `sources/binutils-gdb/gdb/features/rs6000/power-vsx.xml`
Defines the upper 64-bit halves `vs0h`-`vs31h` of VSX registers that do not overlap existing FPR/VMX storage. It integrates with FPU and AltiVec features to reconstruct full VSX state. Risk is exactly that partial nature: these registers are only half of the VSX story.

## `sources/binutils-gdb/gdb/features/rs6000/power64-core.xml`
64-bit POWER core register schema with widened GPRs, `pc`, `msr`, `lr`, `ctr`, but still 32-bit `cr` and `xer`. It is the base feature for 64-bit PowerPC/POWER targets. Study note: mixed-width control registers are intentional and reflect architecture, not schema inconsistency.

## `sources/binutils-gdb/gdb/features/rs6000/power64-htm-core.xml`
64-bit variant of checkpointed HTM core/control state. The `cr0`-`cr31` checkpoint regs are widened to 64 bits, while `ccr`/`cxer` remain 32-bit and `clr`/`cctr` are 64-bit. Risk is easy size confusion with the 32-bit HTM-core variant.

## `sources/binutils-gdb/gdb/features/rs6000/power64-linux.xml`
Linux-only POWER pseudo-register feature for 64-bit targets: `orig_r3` and `trap`, both 64-bit. It exists to pair with 64-bit core descriptions. Study note: same names as the 32-bit file, different widths.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32.c`
Generated generic 32-bit PowerPC target description with core and FPU features. It sets architecture `powerpc:common`, emits regnums matching classic GDB layout, and stores the result in `tdesc_powerpc_32`. Risk is mostly historical compatibility: many downstream components assume `pc` at `64` and `fpscr` at `70`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32.xml`
Top-level generic 32-bit PowerPC UISA target description including `power-core.xml` and `power-fpu.xml`. It models a user-level PowerPC without OS-specific pseudo-registers. Study note: comments make explicit that this is a UISA-only view, not a full privileged/system description.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32l.c`
Generated 32-bit PowerPC Linux description. It adds the Linux feature after core and FPU, putting `orig_r3` and `trap` at `71` and `72`. The integration role is generic PowerPC plus Linux syscall/debug state; risk is using it where a bare-metal or non-Linux stub expects only 71 registers.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-32l.xml`
Top-level 32-bit PowerPC Linux XML target including core, FPU, and Linux pseudo-registers. It is the declarative source for the generated Linux-specific builder. Study note: feature composition cleanly separates architectural UISA state from OS-provided syscall bookkeeping.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403.c`
Generated target description for PowerPC 403-class processors. It composes core, FPU, full OEA, then a `403` feature with implementation-specific debug/timer/cache-control registers. Risk is the sheer amount of fixed numbering: this description depends on stable offsets deep into privileged register space, so any partial reuse must be done carefully.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403.xml`
XML source for the PowerPC 403 description, including core, FPU, OEA, and a 403-specific feature block. The 403 block adds debug and timer registers without explicit types, leaving them as raw 32-bit integers. Study note: processor-specific feature naming is plain `"403"`, reflecting older target-description conventions.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.c`
Generated description for PowerPC 403GC, structurally like 403 but with extra registers such as `zpr`, `pid`, `sgr`, `dcwr`, `tbhu`, `tblu`. It integrates as a superset of 403-specific state. Main risk is variant confusion: 403 and 403GC share much of the same numbering prefix but diverge later.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-403gc.xml`
XML target for 403GC, composing core/FPU/OEA plus a `403GC` implementation-specific feature. It adds a few MMU/cache/timebase-related registers beyond the 403 base. Study note: because the additional regs are appended, the file documents a strict superset relationship relative to `powerpc-403.xml`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-405.c`
Generated PowerPC 405 description. It includes core and FPU, then a 405-specific feature block with many implementation SPRs but notably no general `OEA` include, so the visible privileged-state subset is narrower and handpicked. Risk/study point: some register numbers jump directly to classic OEA/OCD values, so this is a compatibility-oriented sparse layout rather than a fresh dense schema.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-405.xml`
XML source for the PowerPC 405 target description. It includes core/FPU and defines a `405` feature with explicit sparse regnums on anchors like `pvr`, `icdbdr`, `zpr`, and `ccr0`. Study note: unlike 403/603 family files, it does not include `power-oea.xml`, making the implemented SPR subset intentionally selective.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-505.c`
Generated PowerPC 505 description combining core, FPU, OEA, and a tiny `505` feature with `eie`, `eid`, and `nri`. Its role is a variant-specific extension over the generic classic PowerPC/OEA baseline. Risk is low; the main study point is that some processor variants need only a few extra registers once the shared OEA block is present.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-505.xml`
XML target for PowerPC 505, including core, FPU, OEA, and a small `505` feature block. It is the declarative source for the corresponding generated C file. Study note: all extra regs are raw 32-bit state, so architecture meaning must come from external manuals.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-601.c`
Generated PowerPC 601 description. Key special case is that the core feature includes extra register `mq` at regnum `124`, reflecting pre-standard POWER/601 differences, followed by FPU, OEA, and a small `601` feature. The main risk is assuming `org.gnu.gdb.power.core` is uniform across processors; 601 intentionally bends that assumption.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-601.xml`
XML target for PowerPC 601 with an inline custom `org.gnu.gdb.power.core` feature to accommodate `mq`. It then includes standard FPU and OEA plus a `601` implementation block. Study note: this is one of the few files where the core schema itself is specialized rather than extended, so it deserves special attention when comparing PowerPC targets.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-602.c`
Generated PowerPC 602 description with standard core/FPU/OEA plus a `602` variant feature containing `hid*`, `iabr`, `tcr`, `ibr`, `esasrr`, `sebr`, `ser`, `sp`, `lt`. Integration is classic PowerPC baseline plus 602-specific supervisory/debug state. Risk is naming ambiguity around `sp`: here it is a processor-specific register, not the general stack pointer.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-602.xml`
XML source for PowerPC 602, composed from core, FPU, OEA, and the `602` feature block. Sparse numbering starts at `124` for `tcr`, anchoring the rest by order. Study note: the plain names in the extension block are terse and historically specific, so debugging meaning depends heavily on CPU-family context.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-603.c`
Generated PowerPC 603/603e description with core, FPU, OEA, and `603`-specific MMU/cache lookup registers like `dmiss`, `dcmp`, `hash1`, `hash2`, `imiss`, `icmp`, `rpa`. It is a straightforward composition over the common classic PowerPC base. Main study note is that these added regs are exactly the sort of implementation-specific state a low-level kernel/debug stub would need to expose for fault analysis.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-603.xml`
XML target for PowerPC 603 or 603e, including core, FPU, OEA, and a small `603` feature block. Its purpose is to advertise the extra translation/cache-fault-related SPRs beyond the generic baseline. Risk is minimal beyond variant selection: these names are 603-family specific and should not be generalized across all PowerPC targets.
