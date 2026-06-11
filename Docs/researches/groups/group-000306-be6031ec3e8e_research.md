## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx64l.c`
Generated C initializer for a PowerPC ISA 2.07, 64-bit, Linux, little-endian style target description used by GDB. Important symbols are `tdesc_powerpc_isa207_vsx64l` and `initialize_tdesc_powerpc_isa207_vsx64l`; they allocate a `target_desc`, set architecture to `powerpc:common64`, then materialize feature blocks for core, FPU, Linux syscall metadata, AltiVec, VSX, and ISA 2.07 extras like `ppr`, `dscr`, `tar`, EBB, and PMU registers. It depends on `osabi.h`, `target-descriptions.h`, and the XML schema that generated it; its integration role is to provide the concrete register numbering/types GDB will expose when this target variant is selected. Main risk is silent drift between XML and consumers: register numbers, widths, or optional save/restore bits (`0` for some EBB/PMU regs) are ABI-relevant and must stay stable.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-isa207-vsx64l.xml`
Declarative source for the above target description. It sets `powerpc:common64` and composes the final layout via `xi:include` of reusable feature fragments (`power64-core.xml`, `power-fpu-isa205.xml`, Linux, AltiVec, VSX, PPR/DSCR/TAR/EBB/PMU). Dependency structure is the main point here: this file is an integration manifest rather than a register list. Study note: this is the authoritative place to understand feature composition; risks come from include ordering and fragment edits changing generated register numbering or availability.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.c`
Generated 32-bit PowerPC VSX target description without Linux-only syscall pseudo-registers. It defines `tdesc_powerpc_vsx32`, sets architecture `powerpc:common`, then emits core, FPU, AltiVec, and VSX registers, including the `vec128` union and `vs0h`-`vs31h` high halves. Dependencies are the target-description helpers and the XML source; its role is the runtime C form consumed by GDB’s target-description registry. Risk centers on register-number continuity across features, especially where core uses sparse numbering (`pc` at 64) while vector features continue from 71.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32.xml`
XML manifest for a user-level 32-bit PowerPC view with AltiVec and VSX. It includes `power-core.xml`, `power-fpu.xml`, `power-altivec.xml`, and `power-vsx.xml`, with no OSABI and no Linux pseudo-register fragment. Integration role is a reusable composition point for non-Linux or OS-neutral debugging. Risk is low here except that fragment reuse means any change to included files propagates to multiple targets.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.c`
Generated 32-bit PowerPC VSX description with Linux-specific pseudo-registers. Compared with `powerpc-vsx32.c`, it adds the `org.gnu.gdb.power.linux` feature containing `orig_r3` and `trap`, shifting subsequent vector register numbering. This file integrates OS-specific register exposure into the otherwise user-level PowerPC layout. Risk: tooling that assumes the non-Linux numbering will misread vector/VSX registers if it accidentally uses this layout.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx32l.xml`
XML composition for 32-bit PowerPC with Linux extras, AltiVec, and VSX. The important difference from `powerpc-vsx32.xml` is inclusion of `power-linux.xml` between FPU and vector fragments. Its role is to make Linux-only pseudo-registers part of the generated ABI. Study note: this file is a clear example of how GDB distinguishes OS-neutral and OS-specific layouts by fragment inclusion rather than ad hoc C logic.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64.c`
Generated 64-bit PowerPC VSX description without Linux pseudo-registers. It uses `powerpc:common64`, 64-bit general registers, 32-bit condition/XER fields where appropriate, and the same AltiVec/VSX type construction pattern as the 32-bit variant. Integration role is the 64-bit user-level layout for GDB’s PowerPC backend. Risk is mainly mixed-width correctness: core uses both 64-bit and 32-bit fields, so any consumer assuming uniform width would be wrong.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64.xml`
XML source for a 64-bit user-level PowerPC target with FPU, AltiVec, and VSX. It includes `power64-core.xml` plus shared vector/floating-point fragments. Its dependency structure mirrors the 32-bit manifest but swaps in the 64-bit core fragment. Study note: these XML manifests are the compact way to compare architectural deltas across families.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.c`
Generated 64-bit PowerPC VSX description with Linux-only pseudo-registers. Key addition is `org.gnu.gdb.power.linux` with 64-bit `orig_r3` and `trap`, after which AltiVec and VSX numbering continues. Integration role is the Linux-flavored 64-bit PowerPC user-register ABI as seen by GDB. Risk is the same as other `*l` variants: pseudo-register insertion changes downstream numbering and must match remote stubs/kernel interfaces.

## `sources/binutils-gdb/gdb/features/rs6000/powerpc-vsx64l.xml`
XML manifest for 64-bit PowerPC, Linux, AltiVec, and VSX. It differs from the OS-neutral form by including `power64-linux.xml`. Its role is composition, not algorithmic behavior. Risk comes from transitive fragment edits and from assuming the XML comment about “Linux-only special registers” is merely documentation; it directly affects the generated register table.

## `sources/binutils-gdb/gdb/features/rs6000/rs6000.c`
Generated target description for historical IBM RS/6000 rather than standard PowerPC. Important symbols are `tdesc_rs6000` and its initializer, which use architecture `rs6000:6000`, define a custom core with `cnd`, `cnt`, and `mq`, and preserve historical `fpscr` numbering at regnum 71. Integration role is to let GDB expose a pre-PowerPC ABI-compatible register file. Biggest risk is historical compatibility: this file is intentionally nonstandard, so “cleanup” toward PowerPC conventions would likely break old targets.

## `sources/binutils-gdb/gdb/features/rs6000/rs6000.xml`
Authoritative XML for the RS/6000 description. Unlike the compositional PowerPC XML files, it defines features inline because both the core and FPU diverge from the shared PowerPC fragments. Important details are comments calling out nonstandard fields and historical `fpscr` regnum 71. Study note: this is a good example of when the feature library is insufficient and a bespoke target description is required.

## `sources/binutils-gdb/gdb/features/rx.c`
Generated target description for Renesas RX. It creates two flag types, `psw_flags` and `fpsw_flags`, then registers general/special state such as `usp`, `isp`, `psw`, `pc`, `fpsw`, and 64-bit `acc`. Dependencies are `osabi.h`/`target-descriptions.h`; integration role is a fully self-contained target description without external XML includes at generation time. Risk: flag-bit semantics are dense and easy to break; wrong bit positions would make debugger status rendering misleading even if raw register reads still work.

## `sources/binutils-gdb/gdb/features/rx.xml`
Declarative RX target description defining the same two flag layouts and special registers. Important configuration is the exact flag-field mapping for `psw_flags` and `fpsw_flags`, plus the choice of pointer-like types for `r0`, `usp`, `isp`, `intb`, and code pointers for `pc`, `bpc`, `fintv`. It serves as the schema source for the generated C and as readable documentation of RX machine state. Risk is mainly semantic drift between architectural manuals and this encoded bitfield layout.

## `sources/binutils-gdb/gdb/features/s390-acr.xml`
Reusable S/390 access-register fragment. It declares `acr0`-`acr15` as 32-bit `uint32` in group `access`, and is included by many 31-bit and 64-bit S/390 target manifests. Its integration role is shared composition; no standalone architecture or OSABI is set here. Study note: fragment-level reuse is heavy in the S/390 family, so auditing one include affects many generated targets.

## `sources/binutils-gdb/gdb/features/s390-core32.xml`
Core 31-bit S/390 register fragment with 32-bit PSW pieces and 16 general registers. Important configuration is the use of `group="psw"` and `group="general"` for UI grouping in GDB. It is a dependency for ESA/390-style Linux descriptions. Risk is low, but any change to field widths would ripple through multiple generated files.

## `sources/binutils-gdb/gdb/features/s390-core64.xml`
Core fragment for 31-bit user code running in z/Architecture mode, modeled as split high/low 32-bit halves (`r0h`/`r0l` ... `r15h`/`r15l`). This is a subtle compatibility layer rather than a plain 64-bit core. Integration role is to encode the z/Architecture register view while preserving 31-bit user-mode semantics. Main risk is misunderstanding this as a normal 64-bit core; register numbering and semantics differ materially from `s390x-core64.xml`.

## `sources/binutils-gdb/gdb/features/s390-fpr.xml`
Shared S/390 floating-point register fragment. It defines `fpc` and `f0`-`f15` as 64-bit doubles, grouped under `float`. This fragment is reused across both 31-bit and 64-bit S/390 descriptions, stabilizing FPR numbering and type semantics. Risk is mostly transitive: an edit here changes every composed S/390 target.

## `sources/binutils-gdb/gdb/features/s390-gs-linux64.c`
Generated 31-bit Linux-on-z/Architecture target with tracing, vector, and guarded-storage features. It composes split core regs, access regs, FPRs, Linux pseudo-registers (`orig_r2`, `last_break`, `system_call`), TDB trace regs, vector types/registers, and guarded-storage plus broadcast-control guarded-storage regs. Integration role is a high-feature S/390 runtime description for GDB. Risk is high register-layout sensitivity: feature additions advance numbering substantially, and `save-restore=0` semantics on `last_break` matter for debugger state preservation.

## `sources/binutils-gdb/gdb/features/s390-gs-linux64.xml`
XML manifest for the above S/390 variant. It sets architecture `s390:31-bit`, OSABI `GNU/Linux`, includes core/access/FPR fragments, defines Linux system registers inline, then includes TDB, vector, GS, and GSBC fragments. This file is the clearest summary of that target’s capability set. Study note: compare this manifest to `s390-linux64*.xml` to track feature growth over time.

## `sources/binutils-gdb/gdb/features/s390-gs.xml`
Reusable guarded-storage feature fragment. It defines `gsd`, `gssm`, and `gsepla`, all 64-bit, grouped as `gs`, with `gsepla` typed as `data_ptr`. Its role is to bolt guarded-storage state onto richer S/390 target descriptions. Risk is low except that pointer typing and width are ABI-significant for pretty-printing and save/restore policy.

## `sources/binutils-gdb/gdb/features/s390-gsbc.xml`
Companion fragment for guarded-storage broadcast-control registers. It mirrors `s390-gs.xml` with `bc_`-prefixed names and the same widths/types. Integration role is additive feature composition for advanced S/390 Linux targets. Study note: the naming symmetry with `s390-gs.xml` suggests consumers may reason about these as paired register sets.

## `sources/binutils-gdb/gdb/features/s390-linux32.c`
Generated minimal 31-bit Linux ESA/390 target description. It includes core32 regs, access regs, FPRs, and a small Linux feature exposing only `orig_r2`. Integration role is the baseline Linux S/390 user-space register ABI for GDB. Risk is compatibility drift as later variants add more Linux pseudo-registers; this baseline must remain stable for older kernels/stubs.

## `sources/binutils-gdb/gdb/features/s390-linux32.xml`
XML manifest for the baseline 31-bit ESA/390 Linux description. It includes `s390-core32.xml`, `s390-acr.xml`, and `s390-fpr.xml`, then defines only `orig_r2` in the Linux feature. Its purpose is compact composition of the simplest Linux-visible register set. Study note: this is the reference point for `v1` and `v2` extensions.

## `sources/binutils-gdb/gdb/features/s390-linux32v1.c`
Generated 31-bit ESA/390 Linux description with `last_break` added. It is the same as the baseline plus a non-save/restore `code_ptr` pseudo-register at regnum 52. Integration role is a versioned target layout tracking newer kernel/debugger metadata exposure. Risk: version naming is external to the file; consumers must select the right description rather than guessing based on architecture alone.

## `sources/binutils-gdb/gdb/features/s390-linux32v1.xml`
XML source for the `v1` 31-bit Linux target. Important detail is the inline Linux feature with `orig_r2` and `last_break` marked `save-restore="no"`. It composes the same shared fragments as the baseline and only changes the Linux block. Study note: versioned S/390 descriptors evolve incrementally by adding pseudo-registers, which is easy to audit in XML.

## `sources/binutils-gdb/gdb/features/s390-linux32v2.c`
Generated 31-bit ESA/390 Linux description with both `last_break` and `system_call`. Compared with `v1`, it adds a 32-bit `system_call` register at regnum 53. Integration role is another versioned register ABI for GDB’s S/390 Linux support. Risk is mistaken fallback: using `v1` against a `v2` producer would shift expectations about trailing registers.

## `sources/binutils-gdb/gdb/features/s390-linux32v2.xml`
XML manifest for the `v2` 31-bit Linux description. The inline Linux feature contains three regs: `orig_r2`, `last_break`, and `system_call`. It is otherwise unchanged from earlier manifests. Study note: S/390 version suffixes here encode Linux pseudo-register growth, not core architecture differences.

## `sources/binutils-gdb/gdb/features/s390-linux64.c`
Generated description for 31-bit Linux user code on a z/Architecture machine, using split high/low GPRs from `s390-core64.xml`. It adds only `orig_r2` on top of core64/access/FPR. Integration role is the minimal z/Architecture-backed 31-bit Linux layout. Risk comes from the potentially confusing filename: `linux64` here refers to machine mode backing the 31-bit user view, not a full 64-bit user ABI.

## `sources/binutils-gdb/gdb/features/s390-linux64.xml`
XML manifest for the above hybrid 31-bit-on-z/Architecture target. It includes `s390-core64.xml` rather than `s390x-core64.xml`, which is the key architectural choice. Its Linux feature exposes only `orig_r2`. Study note: distinguishing `s390-core64` from `s390x-core64` is essential when reading S/390 target descriptions.

## `sources/binutils-gdb/gdb/features/s390-linux64v1.c`
Generated `v1` form of the hybrid 31-bit-on-z/Architecture Linux target. It extends the minimal form with non-save/restore `last_break`. Integration role is a versioned evolution matching richer kernel or remote target metadata. Risk is the same version-selection issue as other `v1`/`v2` files.

## `sources/binutils-gdb/gdb/features/s390-linux64v1.xml`
XML manifest for the `v1` hybrid target. Core/access/FPR composition stays the same; only the Linux block grows to include `last_break`. This file is useful for comparing version deltas without reading generated C. Risk is minimal beyond transitive include changes.

## `sources/binutils-gdb/gdb/features/s390-linux64v2.c`
Generated `v2` hybrid target adding both `last_break` and `system_call`. It keeps split GPR halves and adds system-call metadata at the end of the Linux feature. Integration role is the richest non-vector/non-trace 31-bit-on-z/Architecture Linux layout in this subset. Risk is regnum drift if any feature ordering changes.

## `sources/binutils-gdb/gdb/features/s390-linux64v2.xml`
XML source for the `v2` hybrid layout. Key configuration is the three-register Linux feature layered over `s390-core64`, `s390-acr`, and `s390-fpr`. It acts as the human-readable spec for the generated file above. Study note: the XML manifests are better than the C when you need to reason about composition rather than numbering.

## `sources/binutils-gdb/gdb/features/s390-tdb.xml`
Reusable S/390 tracing/debug block fragment. It declares `tdb0`, `tac`, `tct`, `atia`, and `tr0`-`tr15` as 64-bit regs in group `tdb`. Integration role is additive capability composition for TE/TEVX/GS variants. Risk is mostly semantic: names are architecture-specific and consumers must not assume generic trace-register behavior.

## `sources/binutils-gdb/gdb/features/s390-te-linux64.c`
Generated 31-bit-on-z/Architecture Linux description with TDB trace registers but no vector or guarded-storage support. It layers Linux `orig_r2`/`last_break`/`system_call` over split core, access, FPR, and then appends the `org.gnu.gdb.s390.tdb` feature. Integration role is a mid-tier feature profile between plain Linux and vector-enabled variants. Risk is feature-profile confusion; this target and the `tevx` one differ only by appended features, not architecture.

## `sources/binutils-gdb/gdb/features/s390-te-linux64.xml`
XML manifest for the TE variant. It includes the shared fragments plus inline Linux system registers and `s390-tdb.xml`. This file’s main value is expressing that TE support is purely additive. Study note: if debugging feature mismatches, the include list here is the quickest checklist.

## `sources/binutils-gdb/gdb/features/s390-tevx-linux64.c`
Generated 31-bit-on-z/Architecture Linux target with both TDB and vector extensions. It combines the TE register set with the complex `org.gnu.gdb.s390.vx` feature, including vector type definitions and mixed 64/128-bit vector registers (`v0l`-`v15l`, `v16`-`v31`). Integration role is a richer machine-state contract for advanced S/390 targets. Risk is substantial around vector register modeling: lower-half-only naming for `v0l`-`v15l` is nonobvious and must match remote protocol expectations.

## `sources/binutils-gdb/gdb/features/s390-tevx-linux64.xml`
XML manifest for the TE+VX variant. It composes the TE profile and adds `s390-vx.xml`. Its role is composition-only, but it makes the feature layering explicit and easy to compare with TE or GS manifests. Study note: this manifest demonstrates the modularity of S/390 target descriptions especially clearly.

## `sources/binutils-gdb/gdb/features/s390-vx-linux64.c`
Generated 31-bit-on-z/Architecture Linux target with vector extension but without TDB or guarded-storage. Important symbols are the same pattern as other generated files; important content is the `vec128` union and vector register bank appended after Linux system registers. Integration role is the vector-capable but non-trace baseline for this architecture mode. Risk is that vector-capable and non-vector descriptions have different trailing register numbers, so tool selection must be exact.

## `sources/binutils-gdb/gdb/features/s390-vx-linux64.xml`
XML manifest for the vector-only 31-bit-on-z/Architecture Linux target. It includes core64/access/FPR, inline Linux system regs, and `s390-vx.xml`. This is the simplest manifest that introduces S/390 vector register typing. Study note: useful as the minimal example for understanding the S/390 VX fragment in context.

## `sources/binutils-gdb/gdb/features/s390-vx.xml`
Reusable S/390 vector-extension fragment. It defines vector aliases (`v4f`, `v2d`, `v16i8`, `v8i16`, `v4i32`, `v2i64`), wraps them in the `vec128` union, then declares partial and full vector registers. Integration role is shared vector-state composition across multiple S/390 targets. Risk is representational subtlety: `v0l`-`v15l` are only 64-bit lower halves while `v16`-`v31` are full 128-bit unions, so consumers must understand the architectural asymmetry.

## `sources/binutils-gdb/gdb/features/s390x-core64.xml`
Core fragment for true 64-bit S/390x user-space. It defines 64-bit PSW parts and 64-bit `r0`-`r15`, grouped as `psw` and `general`. This is the base shared by all `s390x-*` target manifests in the subset. Risk is low, but confusing it with `s390-core64.xml` would lead to incorrect mental models about split versus unified GPRs.

## `sources/binutils-gdb/gdb/features/s390x-gs-linux64.c`
Generated 64-bit S/390x Linux description with TDB, vector, GS, and GSBC features. It uses true 64-bit core regs, 32-bit access regs, 64-bit `orig_r2`, 64-bit `last_break`, and 32-bit `system_call`, then appends TDB/vector/guarded-storage features. Integration role is the richest S/390x profile in this subset. Risk is mixed-width Linux metadata: not every Linux pseudo-register is 64-bit even on a 64-bit target.

## `sources/binutils-gdb/gdb/features/s390x-gs-linux64.xml`
XML composition for the richest S/390x Linux profile shown here. It includes `s390x-core64.xml`, `s390-acr.xml`, `s390-fpr.xml`, inline Linux regs, and then TDB/VX/GS/GSBC fragments. This file is essentially the feature matrix for a high-end S/390x target. Study note: the XML comments clearly distinguish 64-bit user-level code from the hybrid 31-bit-on-z/Architecture files.

## `sources/binutils-gdb/gdb/features/s390x-linux64.c`
Generated minimal 64-bit S/390x Linux description. It provides only core64, access, FPR, and `orig_r2`, with no extra Linux metadata or extension features. Integration role is the baseline 64-bit user-space S/390x target description. Risk is mostly compatibility with richer variants: later added pseudo-registers are absent here by design.

## `sources/binutils-gdb/gdb/features/s390x-linux64.xml`
XML manifest for the baseline S/390x Linux target. It includes `s390x-core64.xml`, `s390-acr.xml`, `s390-fpr.xml`, and defines only `orig_r2` in the Linux feature. Its purpose is to anchor the versioned and extended S/390x variants. Study note: this is the cleanest place to learn the minimal S/390x user-visible register set.

## `sources/binutils-gdb/gdb/features/s390x-linux64v1.c`
Generated `v1` S/390x Linux description adding `last_break` to the baseline. Core and FPR state are unchanged; only the Linux pseudo-register block grows. Integration role is a versioned step in Linux-specific metadata support. Risk: version suffixes matter because regnums after the Linux block change in extension-bearing variants.

## `sources/binutils-gdb/gdb/features/s390x-linux64v1.xml`
XML source for the S/390x `v1` Linux target. Its notable configuration is `last_break` marked `save-restore="no"` and typed as a 64-bit `code_ptr`. It is otherwise the baseline manifest. Study note: Linux pseudo-register policy is encoded here, not in handwritten C.

## `sources/binutils-gdb/gdb/features/s390x-linux64v2.c`
Generated `v2` S/390x Linux description adding both `last_break` and `system_call`. It is the richest non-TDB/non-vector S/390x profile in the subset. Integration role is a versioned core Linux contract before optional extension features are layered in other files. Risk is mixed-width handling again: `system_call` stays 32-bit on a 64-bit target.

## `sources/binutils-gdb/gdb/features/s390x-linux64v2.xml`
XML manifest for the S/390x `v2` Linux profile. It exposes the three-register Linux feature and otherwise reuses the shared core/access/FPR fragments. Its role is specification for generation and easy human diffing against `v1`. Study note: comparing these versioned XMLs is a reliable way to track protocol evolution.

## `sources/binutils-gdb/gdb/features/s390x-te-linux64.c`
Generated 64-bit S/390x Linux target with TDB trace support but no vector or guarded-storage features. It appends the TDB bank after core/access/FPR and Linux system regs. Integration role is the trace-enabled midpoint in the S/390x feature ladder. Risk is selection accuracy: TE, TEVX, VX, and GS variants are architecturally close but register-layout incompatible past the shared prefix.

## `sources/binutils-gdb/gdb/features/s390x-te-linux64.xml`
XML manifest for the S/390x TE variant. Important configuration is inclusion of `s390-tdb.xml` after the inline Linux feature. Its purpose is purely compositional. Study note: this file highlights the consistent layering pattern used across S/390 and S/390x families.

## `sources/binutils-gdb/gdb/features/s390x-tevx-linux64.c`
Generated 64-bit S/390x Linux target with both TDB and vector extensions. It combines true 64-bit core state, Linux pseudo-registers, TDB trace regs, and the S/390 vector model. Integration role is a high-capability runtime target description for GDB. Risk lies in the long chained numbering and the hybrid vector register scheme, which makes off-by-one or wrong-feature selection especially costly.

## `sources/binutils-gdb/gdb/features/s390x-tevx-linux64.xml`
XML manifest for the S/390x TE+VX profile. It composes core/access/FPR, Linux metadata, TDB, and VX features. Its main value is showing the exact feature set without scanning generated C. Study note: the file is a good reference for “which advanced features are enabled” on this profile.

## `sources/binutils-gdb/gdb/features/s390x-vx-linux64.c`
Generated 64-bit S/390x Linux description with vectors but without TDB or guarded-storage. It creates the same vector types and registers as other VX-enabled files, appended after Linux system regs. Integration role is the vector-capable baseline for S/390x. Risk is again the partial/full vector register split and the fact that vector support changes register numbering for anything appended later.

## `sources/binutils-gdb/gdb/features/s390x-vx-linux64.xml`
XML manifest for the vector-only S/390x Linux profile. It includes `s390-vx.xml` after the inline Linux feature. Purpose is straightforward composition and feature selection. Study note: this is the smallest S/390x manifest that still exercises vector-type definitions.

## `sources/binutils-gdb/gdb/features/sparc/sparc32-cp0.xml`
Reusable SPARC32 control-processor/system register fragment. It defines `y`, `psr`, `wim`, `tbr`, `pc`, `npc`, `fsr`, and `csr` with explicit regnums 64-71. Integration role is shared inclusion for 32-bit SPARC target manifests. Risk: explicit regnums make this fragment sensitive to any attempted reuse with a different core/FPU numbering scheme.

## `sources/binutils-gdb/gdb/features/sparc/sparc32-cpu.xml`
SPARC32 general-register fragment covering `g*`, `o*`, `l*`, and `i*` windows with regnums 0-31. Important configuration is naming `sp` and `fp` aliases directly in the register file. It serves as the user-register baseline for 32-bit SPARC descriptions. Study note: register windows are represented as flat named registers here; the dynamic windowing behavior is outside this file.

## `sources/binutils-gdb/gdb/features/sparc/sparc32-fpu.xml`
SPARC32 floating-point fragment with `f0`-`f31` as 32-bit singles at regnums 32-63. Integration role is straightforward: it fills the FPU slot between CPU regs and control regs in full target descriptions. Risk is minimal, but the explicit numbering means fragment reuse assumes the standard SPARC layout.

## `sources/binutils-gdb/gdb/features/sparc/sparc32-solaris.c`
Generated Solaris/SPARC32 target description. It sets architecture `sparc`, OSABI Solaris, and instantiates CPU, CP0, and FPU features exactly matching the three XML fragments. Integration role is the runtime description GDB uses for 32-bit Solaris SPARC targets. Risk is low; this file is mostly a flattened form of the XML includes.

## `sources/binutils-gdb/gdb/features/sparc/sparc32-solaris.xml`
XML manifest for 32-bit Solaris SPARC. It composes `sparc32-cpu.xml`, `sparc32-cp0.xml`, and `sparc32-fpu.xml` under architecture `sparc` and OSABI Solaris. Purpose is pure composition. Study note: SPARC files are simpler than S/390 because the feature lattice is shallow and regnums are largely fixed in the fragments.

## `sources/binutils-gdb/gdb/features/sparc/sparc64-cp0.xml`
SPARC64 control/system register fragment. It defines `pc`, `npc`, `state`, `fsr`, `fprs`, and `y` at regnums 80-85 with 64-bit widths. Integration role is the control block for SPARC v9 target descriptions. Risk is that SPARC64 moves CP0 numbering higher because the FPU block includes both single and double aliases.

## `sources/binutils-gdb/gdb/features/sparc/sparc64-cpu.xml`
SPARC64 general-register fragment with 64-bit `g*`, `o*`, `l*`, and `i*` registers numbered 0-31. It is the 64-bit analogue of the SPARC32 CPU fragment. Its role is base composition for v9/Solaris descriptions. Study note: type widths change, but naming and numbering patterns remain consistent across SPARC32 and SPARC64.

## `sources/binutils-gdb/gdb/features/sparc/sparc64-fpu.xml`
SPARC64 floating-point fragment. It defines `f0`-`f31` as 32-bit singles plus `f32`, `f34`, ... `f62` as 64-bit doubles at regnums 64-79, reflecting SPARC v9’s aliased FPU layout. Integration role is critical because it fills the numbering gap before CP0 at 80. Risk is representational subtlety: the file exposes both single and double views, so consumers must understand overlap/alias semantics even though the XML itself is flat.

## `sources/binutils-gdb/gdb/features/sparc/sparc64-solaris.c`
Generated Solaris/SPARC64 target description. It sets architecture `sparc:v9`, OSABI Solaris, and flattens CPU, CP0, and mixed-width FPU features into one runtime descriptor. Integration role is the concrete GDB description for 64-bit Solaris SPARC. Risk is mainly around FPU alias interpretation and preserving the regnum partition across fragments.

## `sources/binutils-gdb/gdb/features/sparc/sparc64-solaris.xml`
XML manifest for 64-bit Solaris SPARC. It composes the `sparc64-*` fragments under architecture `sparc:v9`. Purpose is declarative assembly of the SPARC64 register file. Study note: if you need to understand the full layout, the three included fragments map cleanly onto CPU, system, and FPU domains.

## `sources/binutils-gdb/gdb/features/tic6x-c62x-linux.xml`
Minimal TI C6x Linux target manifest for the C62x profile. It sets architecture `tic6x`, OSABI GNU/Linux, and includes only `tic6x-core.xml`. Integration role is the smallest C6x register set in the subset. Risk is low; capability differences are expressed solely by which extra fragments are included.

## `sources/binutils-gdb/gdb/features/tic6x-c64x-linux.xml`
TI C6x Linux manifest for the C64x profile. It composes `tic6x-core.xml` plus `tic6x-gp.xml`, adding the extended A16-A31/B16-B31 register banks. Its role is a higher-capability C6x profile than C62x. Study note: the profile distinction is entirely compositional and thus easy to audit.

## `sources/binutils-gdb/gdb/features/tic6x-c64xp-linux.xml`
TI C6x Linux manifest for the C64x+ profile. It includes core, GP, and `c6xp` extension fragments, yielding the richest C6x description here. Integration role is feature selection for advanced C6x hardware. Risk is register-order dependence across fragment creation functions in the generated C helpers.

## `sources/binutils-gdb/gdb/features/tic6x-c6xp.c`
Generated helper that appends the `org.gnu.gdb.tic6x.c6xp` feature to an existing target description. Important symbol is `create_feature_tic6x_c6xp`, which takes `result` and a starting `regnum`, adds `TSR`, `ILC`, and `RILC`, and returns the next regnum. It depends on `gdbsupport/tdesc.h` rather than the higher-level generated-pattern headers used by full target descriptions, so it is designed for composition by other generated code. Risk is simple but real: fragment order determines numbering.

## `sources/binutils-gdb/gdb/features/tic6x-c6xp.xml`
Feature fragment defining the three C6x+ extension registers `TSR`, `ILC`, and `RILC`. It has no explicit regnums because numbering is assigned by the composing C helper. Integration role is modular feature definition. Study note: this is a clean example of fragment XML that relies on caller-managed numbering.

## `sources/binutils-gdb/gdb/features/tic6x-core.c`
Generated helper for the base TI C6x core feature. `create_feature_tic6x_core` appends A0-A15, B0-B15, `CSR`, and `PC`, returning the next regnum for later fragments. It depends on `gdbsupport/tdesc.h` and is intended to be chained with GP/C6XP feature creators. Risk is that any change in order or count cascades into all composed profiles.

## `sources/binutils-gdb/gdb/features/tic6x-core.xml`
Base TI C6x core register fragment. It defines the A and B register banks plus `CSR` and `PC`, all 32-bit except `PC` being `code_ptr`. Its integration role is the shared foundation for all C6x Linux profiles shown here. Study note: the XML is more useful than the C helper for architecture study because it isolates the actual register set from numbering mechanics.

## `sources/binutils-gdb/gdb/features/tic6x-gp.c`
Generated helper that appends the general-purpose extension bank `A16`-`A31` and `B16`-`B31`. `create_feature_tic6x_gp` mirrors the core helper pattern and returns an updated `regnum`. Integration role is additive composition for C64x/C64x+ profiles. Risk is again numbering dependence on call order.

## `sources/binutils-gdb/gdb/features/tic6x-gp.xml`
Feature fragment for the extended C6x GP register banks. It declares 32-bit `A16`-`A31` and `B16`-`B31` without fixed regnums. Its role is reusable composition for richer C6x targets. Study note: compare with `tic6x-core.xml` to see how profile growth is modeled as pure register-bank extension.

## `sources/binutils-gdb/gdb/features/z80-cpu.xml`
Z80 CPU fragment defining an `af_flags` flag type and the main register set including alternate shadow regs (`af'`, `bc'`, `de'`, `hl'`). Important configuration is that `pc` is modeled as a 32-bit `code_ptr` even though most registers are 16-bit, and `de`/`hl`/`sp`/`ix`/`iy` are typed as pointers. Integration role is the sole feature in the full Z80 target description. Risk is mostly semantic: alternate-register naming with apostrophes and the widened `pc` type may surprise consumers.

## `sources/binutils-gdb/gdb/features/z80.c`
Generated full Z80 target description. It sets architecture `z80`, creates the `af_flags` type, and emits the register list in the same order as the XML, storing it in `tdesc_z80`. Integration role is the runtime descriptor used by GDB. Risk centers on exact flag-bit mapping and on correctly handling names containing apostrophes in downstream code or tooling.

## `sources/binutils-gdb/gdb/features/z80.xml`
Top-level XML manifest for the Z80 target. It sets architecture `z80` and includes only `z80-cpu.xml`, so the entire layout is effectively defined by that single fragment. Purpose is minimal composition and generation source. Study note: this is one of the simplest target-description manifests in the subset, useful for understanding the general XML-to-generated-C pattern with little feature indirection.
