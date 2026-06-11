## `sources/binutils-gdb/gdb/features/rs6000/powerpc-604.c`
Generated constructor for GDB’s PowerPC 604 target description; `initialize_tdesc_powerpc_604` allocates a description, builds `org.gnu.gdb.power.core`, `org.gnu.gdb.power.fpu`, `OEA`, and `604` feature blocks, then stores it in global `tdesc_powerpc_604`. Important details are fixed register numbers and widths, including classic 32-bit GPRs, 64-bit FPRs, OEA SPRs, and 604-specific `hid*`/PMU regs; dependencies are `osabi.h` and `target-descriptions.h`. Integration role is pure data registration for remote/native register layout matching; main risks are silent breakage from regnum/width drift and the lack of an explicit architecture setter in this file, so study it as a generated mapping, not hand-written logic.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-604.xml`
Source schema for the 604 description; it composes `power-core.xml`, `power-fpu.xml`, and `power-oea.xml`, then adds a `604` feature with nine model-specific registers. Important configuration is the absence of an `<architecture>` tag and the simple `<reg name=... bitsize="32"/>` declarations. Integration-wise this is the authoritative editable input for the generated `.c`; risk is that any change here must preserve register ordering expected by the generated output.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64.c`
Generated 64-bit user-level PowerPC description; `initialize_tdesc_powerpc_64` sets architecture via `bfd_scan_arch("powerpc:common64")`, then emits core and FPU features into `tdesc_powerpc_64`. Key symbols are 64-bit GPR/PC/MSR/LR/CTR typing, 32-bit `cr`/`xer`, and classic FPRs plus `fpscr`. It integrates as the baseline common64 target layout; risk centers on ABI-sensitive width choices and register numbering, since there is no OS-specific or vector state here.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64.xml`
Minimal declarative source for the common 64-bit UISA view; it sets `<architecture>powerpc:common64</architecture>` and includes `power64-core.xml` plus `power-fpu.xml`. Purpose is composition, not custom logic. Study note: this is the clean baseline from which Linux/vector/VSX variants are extended.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.c`
Generated common64 plus Linux-only pseudo-register description; after core and FPU it adds `org.gnu.gdb.power.linux` with `orig_r3` and `trap`, stored in `tdesc_powerpc_64l`. Important details are the Linux regs at numbers 71 and 72, immediately after `fpscr`. Integration role is syscall-aware debugging on Linux/PPC64; risk is that Linux-only reg slots shift later feature numbering in derived layouts.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-64l.xml`
XML source for the Linux-flavored common64 target; it sets `powerpc:common64` and includes `power64-core.xml`, `power-fpu.xml`, and `power64-linux.xml`. Purpose is to add Linux special registers without changing the base ISA blocks. The main study point is composition order, because it drives generated reg numbering.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.c`
Generated 32-bit PowerPC 7400 description with AltiVec; it builds core, FPU, OEA, and `org.gnu.gdb.power.altivec`, including vector helper types (`v4f`, `v4i32`, `v8i16`, `v16i8`) and union `vec128`. Important symbols are `vr0`-`vr31`, `vscr`, and `vrsave` at regnums 119-152 after OEA state. It integrates as a full 7400/G4 layout; risk is high sensitivity to vector type naming and reg ordering because the generated type system and register bank must match GDB’s pretty-printing and remote protocol expectations.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-7400.xml`
Declarative source for 7400/G4; it includes `power-core.xml`, `power-fpu.xml`, `power-oea.xml`, and `power-altivec.xml`. There is no local custom feature block beyond composition. Study note: the 7400 specialization is expressed entirely by including the AltiVec fragment, unlike 604/750/860 which add custom model-specific registers.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-750.c`
Generated 32-bit 750/740 description; after core, FPU, and OEA it adds feature `750` with HID, user and supervisor PMU, cache, and thermal registers, published via `tdesc_powerpc_750`. Important detail is sparse numbering in the custom block: `iabr` is 121 and `ummcr0` starts at 124, so some regnums are intentionally unused. Integration role is model-specific SPR coverage for 750-class chips; risk is assuming contiguous numbering or forgetting that XML can override numbering like `regnum="124"`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-750.xml`
Editable source for 750/740; it composes core/FPU/OEA and adds a `750` feature block with explicit `regnum="124"` on `ummcr0`, after which numbering resumes implicitly. That explicit hole is the most important configuration in the file. Study note: this XML shows how generator input preserves historical/non-contiguous regmaps.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-860.c`
Generated 32-bit PowerPC 860/850 description; it combines core, FPU, OEA, and a large `860` feature with embedded-controller, cache, and MMU/debug registers, stored in `tdesc_powerpc_860`. Important symbols are the long custom SPR list from `eie` through `md_dbram1`, all 32-bit. Integration role is embedded-target register exposure; risk is sheer register volume and naming density, which makes off-by-one regnum mistakes hard to spot.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-860.xml`
XML source for 860/850; it includes core/FPU/OEA and declares a large custom `860` feature block with 47 32-bit registers. Purpose is to encode the embedded-specific extension plainly for code generation. Study note: unlike modern composed XMLs, nearly all specialization here is manual register enumeration.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32.c`
Generated common 32-bit user-level PowerPC plus AltiVec description; it sets architecture `powerpc:common`, emits core and FPU, then defines the AltiVec vector types/union and `vr*` registers into `tdesc_powerpc_altivec32`. Important details are vector registers starting at regnum 71 and no Linux/OEA state. Integration role is a compact UISA+vector layout; risk is confusing it with 7400-style descriptions, since this one has no OEA/system SPR block.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32.xml`
Composable XML for common 32-bit plus AltiVec; it sets architecture `powerpc:common` and includes `power-core.xml`, `power-fpu.xml`, and `power-altivec.xml`. Purpose is baseline user-space vector support. Study note: this file is the non-Linux, non-system-register counterpart to many later variants.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.c`
Generated 32-bit Linux + AltiVec description; it sets `powerpc:common`, emits core/FPU, adds Linux `orig_r3` and `trap`, then adds AltiVec types and regs into `tdesc_powerpc_altivec32l`. Important detail is that vector regnums begin at 73 because Linux occupies 71-72. Integration role is Linux user-space vector debugging; risk is regnum shifts relative to the non-Linux variant even though the vector block is otherwise identical.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec32l.xml`
XML source for common 32-bit Linux plus AltiVec; includes `power-core.xml`, `power-fpu.xml`, `power-linux.xml`, and `power-altivec.xml`. Its value is in composition order: Linux precedes AltiVec and therefore changes numbering in generated output. Study note: compare directly with `powerpc-altivec32.xml` to see how small XML changes affect the ABI-facing register map.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64.c`
Generated common64 + AltiVec description; it sets `powerpc:common64`, emits 64-bit core, FPU, and AltiVec helper types/registers into `tdesc_powerpc_altivec64`. Key symbols are 64-bit integer state, 128-bit `vr*`, and no Linux extras. Integration role is PPC64 user-level vector layout; main risk is width mismatch between 64-bit scalar state and 32-bit vector control regs like `vscr`/`vrsave`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64.xml`
Declarative source for common64 with AltiVec; includes `power64-core.xml`, `power-fpu.xml`, and `power-altivec.xml`. It is a pure composition file with no custom registers. Study note: this is the cleanest 64-bit vector baseline before Linux or VSX expansion.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64l.c`
Generated common64 Linux + AltiVec description; after core/FPU it inserts Linux `orig_r3`/`trap`, then defines AltiVec vector types and registers, storing the result in `tdesc_powerpc_altivec64l`. Important detail is the numbering offset: `vr0` starts at 73 rather than 71. Integration role is Linux/PPC64 vector debugging; risk is assuming equivalence with the non-Linux reg map.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-altivec64l.xml`
XML source for common64 Linux + AltiVec; it includes `power64-core.xml`, `power-fpu.xml`, `power64-linux.xml`, and `power-altivec.xml`. Purpose is straightforward composition. Study note: this file is the parent pattern for later Linux+AltiVec+VSX XMLs.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500.c`
Generated e500 description with SPE instead of classic FPU; it sets architecture `powerpc:e500`, emits normal core regs, then `org.gnu.gdb.power.spe` with `ev0h`-`ev31h`, `acc`, and `spefscr`, stored in `tdesc_powerpc_e500`. Important configuration is that SPE high halves occupy regnums 32-63 while `acc` and `spefscr` jump to 73-74, leaving gaps. Integration role is Freescale/NXP e500 debugging; risk is treating this like FPU-based PowerPC, since the feature model and numbering differ materially.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500.xml`
XML source for e500; it sets `powerpc:e500` and includes `power-core.xml` plus `power-spe.xml`. There is no Linux or AltiVec composition here. Study note: the architecture tag is the key differentiator, not a custom feature block.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.c`
Generated Linux e500 description; it sets `powerpc:e500`, emits core and SPE, then adds Linux `orig_r3`/`trap` into `tdesc_powerpc_e500l`. Important quirk: the code creates SPE `acc`/`spefscr` at 73/74 before creating Linux regs at 71/72, so feature creation order is not regnum order. Risk is assuming append order equals register number order when reading generated code.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-e500l.xml`
Linux-flavored e500 XML; it includes `power-core.xml`, `power-spe.xml`, and `power-linux.xml` under architecture `powerpc:e500`. Purpose is to layer syscall-related pseudo-registers onto the SPE baseline. Study note: this is the simplest visible example where Linux composition causes a non-monotonic-looking generated register list.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.c`
Generated common 32-bit Linux ISA 2.05 description; it emits core, ISA-2.05 FPU, and Linux features into `tdesc_powerpc_isa205_32l`. Important detail is `fpscr` being declared as 64 bits here, unlike older 32-bit PowerPC descriptions that use 32-bit `fpscr`; Linux adds `orig_r3` and `trap` at 71-72. Integration role is newer user-space ABI coverage; risk is missing the FPU width change when comparing against older targets.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-32l.xml`
XML source for 32-bit Linux ISA 2.05; it composes `power-core.xml`, `power-fpu-isa205.xml`, and `power-linux.xml` under `powerpc:common`. The notable configuration is the switch from classic `power-fpu.xml` to ISA-2.05 FPU definitions. Study note: the include choice, not local XML content, drives the changed `fpscr` model.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-64l.c`
Generated common64 Linux ISA 2.05 description; it sets `powerpc:common64`, emits 64-bit core, ISA-2.05 FPU, and Linux pseudo-registers into `tdesc_powerpc_isa205_64l`. Key details are 64-bit scalar state and 64-bit `fpscr`. Integration role is the PPC64 Linux baseline for later VSX/HTM extensions; risk is small here, mostly register-width consistency.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-64l.xml`
XML source for common64 Linux ISA 2.05; includes `power64-core.xml`, `power-fpu-isa205.xml`, and `power64-linux.xml`. Purpose is composition of the post-2.05 baseline. Study note: it is the 64-bit analogue of `powerpc-isa205-32l.xml`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec description; it emits core, 64-bit-`fpscr` FPU, Linux regs, then AltiVec types/registers into `tdesc_powerpc_isa205_altivec32l`. Important symbols are unchanged AltiVec `vec128` helpers and vector regnums starting at 73 due to Linux. Integration role is modernized 32-bit vector layout; risk is mixing it up with older `powerpc-altivec32l.c`, where the FPU block differs.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec32l.xml`
XML source for 32-bit Linux ISA 2.05 + AltiVec; it includes `power-core.xml`, `power-fpu-isa205.xml`, `power-linux.xml`, and `power-altivec.xml`. Purpose is layered composition. Study note: this is the first visible file where ISA-2.05 FPU and AltiVec coexist.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec64l.c`
Generated common64 Linux ISA 2.05 + AltiVec description; it sets `powerpc:common64`, emits core/FPU/Linux, then AltiVec types and `vr*` registers into `tdesc_powerpc_isa205_altivec64l`. Important details are 64-bit GPRs plus 64-bit `fpscr`, with AltiVec numbering starting at 73. Integration role is the PPC64 modern vector baseline before VSX; risk is mostly regnum drift across closely related variants.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-altivec64l.xml`
XML source for common64 Linux ISA 2.05 + AltiVec; it includes `power64-core.xml`, `power-fpu-isa205.xml`, `power64-linux.xml`, and `power-altivec.xml`. Purpose is pure composition. Study note: compare this against the non-ISA205 altivec64l XML to isolate only the FPU include change.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec + VSX + PPR + DSCR description; after the usual core/FPU/Linux/AltiVec blocks it adds `org.gnu.gdb.power.vsx` (`vs0h`-`vs31h`), `org.gnu.gdb.power.ppr` (`ppr`), and `org.gnu.gdb.power.dscr` (`dscr`). Important details are the stacked feature model and extra regnums 107-140. Integration role is a richer user-space register map for newer PPC CPUs; risk is cognitive, since many closely named vector/checkpointed registers appear in later files.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx32l.xml`
XML source for the previous layout; it layers `power-vsx.xml`, `power-ppr.xml`, and `power-dscr.xml` on top of the ISA205/Linux/AltiVec baseline. Purpose is explicit feature accretion. Study note: this XML makes the extension ordering very readable, which helps explain the generated numbering.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx64l.c`
Generated PPC64 Linux ISA 2.05 + AltiVec + VSX + PPR + DSCR description; it mirrors the 32-bit file but with 64-bit scalar widths, storing into `tdesc_powerpc_isa205_ppr_dscr_vsx64l`. Important symbols are `vs*h` high halves plus 64-bit `ppr` and `dscr`. Integration role is the 64-bit modern vector/control-state layout; risk is subtle width differences relative to 32-bit despite very similar feature names.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-ppr-dscr-vsx64l.xml`
Composable XML for the PPC64 variant; includes `power64-core.xml`, `power-fpu-isa205.xml`, `power64-linux.xml`, `power-altivec.xml`, `power-vsx.xml`, `power-ppr.xml`, and `power-dscr.xml`. Purpose is to define the same feature stack as the 32-bit file for common64. Study note: only architecture/core/linux fragments differ from the 32-bit XML.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx32l.c`
Generated 32-bit Linux ISA 2.05 + AltiVec + VSX description; it is the same baseline as the PPR/DSCR variant but stops after `org.gnu.gdb.power.vsx`, exposing `vs0h`-`vs31h` without `ppr`/`dscr`. Important details are VSX regnums 107-138 and the reused `vec128` AltiVec type setup. Integration role is a mid-tier modern register layout; risk is confusion with the nearby file that adds only two more features but otherwise looks identical.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx32l.xml`
XML source for 32-bit Linux ISA 2.05 + AltiVec + VSX; it composes up to `power-vsx.xml` and stops there. Purpose is to omit PPR/DSCR from the richer ISA205 stack. Study note: this is the minimal VSX-capable 32-bit Linux definition in the visible set.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx64l.c`
Generated common64 Linux ISA 2.05 + AltiVec + VSX description; it mirrors the 32-bit version with 64-bit scalar widths and stores into `tdesc_powerpc_isa205_vsx64l`. Key symbols are unchanged feature names but wider core/Linux regs. Integration role is the PPC64 VSX baseline before ISA 2.07 additions; risk is mostly maintaining consistency across many nearly duplicated generated files.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa205-vsx64l.xml`
XML source for PPC64 Linux ISA 2.05 + AltiVec + VSX; includes `power64-core.xml`, `power-fpu-isa205.xml`, `power64-linux.xml`, `power-altivec.xml`, and `power-vsx.xml`. Purpose is straight composition. Study note: this XML sits directly below the ISA 2.07 variants in complexity.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx32l.c`
Large generated 32-bit Linux ISA 2.07 description with VSX, PPR, DSCR, TAR, EBB, PMU, and HTM checkpoint state. Important symbols are the extra feature groups `power.tar`, `power.ebb`, `power.linux.pmu`, `power.htm.spr`, `power.htm.core`, `power.htm.fpu`, `power.htm.altivec`, `power.htm.vsx`, `power.htm.ppr`, `power.htm.dscr`, and `power.htm.tar`; notable study point is that `cr0`-`cr31` in `org.gnu.gdb.power.htm.core` are 32-bit checkpointed registers, easy to misread as condition-register fields by name alone. Integration role is full transactional-memory-aware Linux debugging; risks are extreme regmap complexity and the use of the flag argument `0` on many auxiliary regs, which signals they are treated differently from ordinary always-present core regs.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx32l.xml`
XML source for the previous 32-bit HTM-rich layout; it layers many fragments, ending with all HTM-related XML includes. Purpose is to declaratively compose every visible modern PPC Linux feature in one target. Study note: this file is the clearest manifest of feature granularity in the rs6000 target-description system.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.c`
Generated PPC64 Linux ISA 2.07 HTM/VSX-rich description; it mirrors the 32-bit HTM variant but uses common64 core widths and `power64-htm-core.xml` semantics, storing into `tdesc_powerpc_isa207_htm_vsx64l`. Key details are 64-bit checkpointed `cr0`-`cr31`/`clr`/`cctr`, 64-bit PMU and HTM SPRs, and the same checkpointed FPU/AltiVec/VSX/PPR/DSCR/TAR banks. Integration role is the maximal PPC64 Linux transactional-memory register map; main risk is that similarly named normal and checkpointed registers (`ppr` vs `cppr`, `tar` vs `ctar`, etc.) can be confused during maintenance.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-htm-vsx64l.xml`
XML source for the PPC64 HTM-rich layout; it layers the same feature families as the 32-bit file but swaps in `power64-core.xml`, `power64-linux.xml`, and `power64-htm-core.xml`. Purpose is feature composition with the correct 64-bit core/checkpointed-core fragment. Study note: the dedicated `power64-htm-core.xml` include explains the width differences seen in the generated `.c`.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx32l.c`
Generated 32-bit Linux ISA 2.07 non-HTM description; it extends the ISA205 VSX stack with `ppr`, `dscr`, `tar`, `ebb`, and Linux PMU registers, but stops short of checkpointed HTM banks. Important details are new control/perf regs 139-149 and auxiliary regs marked with flag `0` in the EBB/PMU features. Integration role is a modern but non-transactional PPC Linux layout; risk is easy confusion with the HTM variant because the prefixes only diverge late in the file.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx32l.xml`
XML source for 32-bit Linux ISA 2.07 VSX without HTM; it includes the ISA205 baseline plus `power-ppr.xml`, `power-dscr.xml`, `power-tar.xml`, `power-ebb.xml`, and `power-linux-pmu.xml`. Purpose is to add newer control/performance state without checkpointed register banks. Study note: this is the incremental step between ISA205 VSX and full ISA207 HTM support.
