## `sources/binutils-gdb/gdb/fbsd-tdep.c`
Purpose: FreeBSD-wide GDB target glue for core files, `info proc`, signal/AUXV decoding, TLS lookup, vDSO discovery, and ABI registration. Important symbols/config: large sets of FreeBSD ABI constants, `kinfo_proc_layout_*`, per-`gdbarch` cache `fbsd_gdbarch_data`, per-program-space cache `fbsd_pspace_data`, and `fbsd_init_abi` wiring many `set_gdbarch_*` hooks. Dependencies/integration: sits on top of BFD ELF note access, target memory reads, thread/core infrastructure, and `fbsd-tdep.h`; it bridges FreeBSD kernel/core-note layouts into generic GDB services. Risks/study: many hard-coded structure offsets and OS-version conditionals can drift with kernel ABI changes; `fbsd_get_syscall_number` intentionally errors because native code obtains it elsewhere; good study anchors are `fbsd_make_corefile_notes`, `fbsd_core_info_proc_*`, `fbsd_get_siginfo_type`, TLS helpers, and vDSO parsing.

## `sources/binutils-gdb/gdb/fbsd-tdep.h`
Purpose: public declarations for FreeBSD-independent ABI init plus reusable `info proc` formatting and TLS/solib helpers. Important symbols/config: `fbsd_init_abi`, `fbsd_info_proc_files_*`, `fbsd_info_proc_mappings_*`, `fbsd_get_thread_local_address`, `fbsd_skip_solib_resolver`. Dependencies/integration: consumed by architecture-specific FreeBSD handlers that want shared formatting or TLS lookup without reimplementing kernel layout knowledge. Risks/study: header is intentionally narrow, so behavior lives almost entirely in `fbsd-tdep.c`; study it as the external surface of that implementation.

## `sources/binutils-gdb/gdb/features/Makefile`
Purpose: regeneration driver for target-description artifacts: `.dat` regformat files and generated `.c` builders from XML descriptions. Important symbols/config: `WHICH`, `XMLTOC`, `FEATURE_XMLFILES`, `TDESC_CFILES`, `FEATURE_CFILES`, target-specific `*-expedite` lists, and `*-feature` flags that mark feature-based descriptions. Dependencies/integration: depends on `xsltproc`, a configured GDB binary (`maint print c-tdesc`), XSL stylesheets, and `move-if-change`; output feeds GDB/GDBserver target description and regformat tables kept in-tree. Risks/study: this is not part of normal builds, so generated files can go stale; regnum/order and expedite metadata are protocol-sensitive, so edits in XML require regeneration and review.

## `sources/binutils-gdb/gdb/features/aarch64-core.c`
Purpose: generated C builder for the base AArch64 core feature. Important symbols/config: `create_feature_aarch64_core`, `cpsr_flags`, registers `x0`-`x30`, `sp`, `pc`, `cpsr`. Dependencies/integration: uses `gdbsupport/tdesc.h` APIs and mirrors `aarch64-core.xml` for compiled-in target descriptions. Risks/study: register order and CPSR bit layout must match remote protocol/kernel expectations; this file is generated, so source edits belong in XML.

## `sources/binutils-gdb/gdb/features/aarch64-core.xml`
Purpose: canonical XML schema for AArch64 core integer register state and CPSR field semantics. Important symbols/config: feature name `org.gnu.gdb.aarch64.core`, `cpsr_flags` field map, `sp` typed as `data_ptr`, `pc` as `code_ptr`, `cpsr` as 32-bit flags. Dependencies/integration: consumed by remote target-description machinery and by the generator that emitted `aarch64-core.c`. Risks/study: bitfield names encode architectural meaning exposed in UI, so semantic mistakes propagate to register printing; use this file as the authoritative spec, not the generated C.

## `sources/binutils-gdb/gdb/features/aarch64-fpmr.c`
Purpose: generated builder for the AArch64 FP8/FPMR register feature. Important symbols/config: enums `fp8_fmt`, `osc`, `osm`, flags type `fpmr_flags`, single register `fpmr`. Dependencies/integration: extends the AArch64 target description with typed decoding of newer FP8 control fields. Risks/study: typed bitfields rely on exact bit positions and enum values; any architectural revision requires XML regeneration, not manual C edits.

## `sources/binutils-gdb/gdb/features/aarch64-fpmr.xml`
Purpose: source XML for the AArch64 `fpmr` register and its FP8-specific control semantics. Important symbols/config: `fp8_fmt`, `osc`, `osm`, `fpmr_flags`, fields `F8S1/F8S2/F8D/OSM/OSC/LSCALE/NSCALE/LSCALE2`. Dependencies/integration: feeds compiled-in descriptions and allows remote stubs to advertise this feature consistently. Risks/study: feature is new and architecture-specific, so compatibility depends on consumers understanding the same field names and sizes.

## `sources/binutils-gdb/gdb/features/aarch64-fpu.c`
Purpose: generated builder for AArch64 SIMD/FP vector state. Important symbols/config: many vector aliases, unions `vnd/vns/vnh/vnb/vnq/aarch64v`, flags `fpsr_flags` and `fpcr_flags`, registers `v0`-`v31`, `fpsr`, `fpcr`, with `regnum = 34` anchoring numbering. Dependencies/integration: compiled description for NEON/FP state layered after core registers. Risks/study: union typing is what makes pretty register views possible; fixed starting regnum is protocol-relevant.

## `sources/binutils-gdb/gdb/features/aarch64-fpu.xml`
Purpose: canonical XML for AArch64 FP/SIMD register layout and FP status/control fields. Important symbols/config: vector aliases, union `aarch64v`, explicit `v0` regnum `34`, rich `fpsr`/`fpcr` field documentation including AArch32-compat bits. Dependencies/integration: authoritative source for generated C and remote description interchange. Risks/study: descriptive comments carry architectural intent that disappears in generated C; use XML to understand why some apparently inactive bits are still modeled.

## `sources/binutils-gdb/gdb/features/aarch64-gcs-linux.c`
Purpose: generated builder for Linux-specific AArch64 GCS/shadow-stack feature flags. Important symbols/config: `features_flags`, registers `gcs_features_enabled` and `gcs_features_locked`, grouped as `system`. Dependencies/integration: extends AArch64 descriptions when Linux exposes GCS control state. Risks/study: names mirror `PR_SHADOW_STACK_*` constants, so ABI mismatches would directly confuse debugger presentation.

## `sources/binutils-gdb/gdb/features/aarch64-gcs-linux.xml`
Purpose: XML source for Linux AArch64 guarded control stack feature flags. Important symbols/config: 64-bit `features_flags` with enable/write/push bits, two `system` registers. Dependencies/integration: input to generated C and remote target-description negotiation. Risks/study: Linux-specific suffix matters; this is separate from generic AArch64 GCS pointer state.

## `sources/binutils-gdb/gdb/features/aarch64-gcs.c`
Purpose: generated builder for generic AArch64 GCS pointer state. Important symbols/config: single 64-bit `data_ptr` register `gcspr` in `system` group. Dependencies/integration: combined with other AArch64 features when guarded control stack support exists independent of Linux-only flag registers. Risks/study: minimal feature, but naming must stay aligned with architecture docs and remote stubs.

## `sources/binutils-gdb/gdb/features/aarch64-gcs.xml`
Purpose: XML source for the generic AArch64 guarded control stack pointer register. Important symbols/config: feature `org.gnu.gdb.aarch64.gcs`, register `gcspr`. Dependencies/integration: canonical spec for the generated C builder. Risks/study: simple but protocol-visible; changes affect feature detection and register naming.

## `sources/binutils-gdb/gdb/features/aarch64-mte.c`
Purpose: generated builder for AArch64 Memory Tagging Extension system state. Important symbols/config: single register `tag_ctl`, 64-bit `uint64`, `save-restore` false in the XML maps to the generated save/restore flag `0`. Dependencies/integration: adds MTE control state to target descriptions when supported. Risks/study: non-save/restore semantics are important for core/remote behavior; generated file hides that intent unless cross-checked with XML.

## `sources/binutils-gdb/gdb/features/aarch64-mte.xml`
Purpose: XML source for AArch64 MTE control register exposure. Important symbols/config: `tag_ctl`, `group="system"`, `save-restore="no"`. Dependencies/integration: feeds generated C and remote feature advertisement. Risks/study: omitting save/restore is deliberate ABI behavior, not decoration.

## `sources/binutils-gdb/gdb/features/aarch64-pauth.c`
Purpose: generated builder for AArch64 pointer-authentication mask registers. Important symbols/config: registers `pauth_dmask` and `pauth_cmask`, both 64-bit. Dependencies/integration: optional feature layered into AArch64 descriptions to aid pointer-auth decoding. Risks/study: masks are typed as plain `int`, so semantic meaning comes from naming rather than richer flag structure.

## `sources/binutils-gdb/gdb/features/aarch64-pauth.xml`
Purpose: XML source for AArch64 pointer-authentication masks. Important symbols/config: feature `org.gnu.gdb.aarch64.pauth`, registers `pauth_dmask` and `pauth_cmask`. Dependencies/integration: authoritative source for compiled descriptions and remote negotiation. Risks/study: sparse schema means consumers must already know how to interpret mask bits.

## `sources/binutils-gdb/gdb/features/aarch64-sme.c`
Purpose: hand-written dynamic builder for AArch64 SME state whose sizes depend on runtime streaming vector length `svl`. Important symbols/config: `create_feature_aarch64_sme`, registers `svg`, `svcr`, `za`, types `svcr_flags`, `sme_bv`, `sme_bvv`, and `za` bit size `pow(svl, 2) * 8`. Dependencies/integration: unlike XML-generated features, this is programmatic because `ZA` is matrix-sized and depends on discovered hardware state. Risks/study: runtime sizing and `std::pow` use are the key complexity; study how `svl` maps to bytes, vectors, and matrix dimensions.

## `sources/binutils-gdb/gdb/features/aarch64-sme2.c`
Purpose: hand-written dynamic builder for AArch64 SME2 extension state. Important symbols/config: `create_feature_aarch64_sme2`, vector type `sme2_bv`, register `zt0` sized to fixed 512 bits. Dependencies/integration: added only when SME ZA state is available, extending the SME description. Risks/study: relationship to SME is encoded only in comments and caller behavior, not enforced by this function itself.

## `sources/binutils-gdb/gdb/features/aarch64-sve.c`
Purpose: hand-written dynamic builder for AArch64 SVE state, where register widths scale with runtime vector length. Important symbols/config: `create_feature_aarch64_sve`, many scalable vector/union types, `fpsr_flags`, `fpcr_flags`, `z0`-`z31`, predicates `p0`-`p15`, `ffr`, and `vg`. Dependencies/integration: used instead of fixed XML because SVE register width is target-dependent; integrates scalable FP/vector state into target descriptions. Risks/study: scale propagation (`128 * scale` for Z, `16 * scale` for P/FFR) is the core ABI rule; errors here break packet sizing.

## `sources/binutils-gdb/gdb/features/aarch64-tls.c`
Purpose: hand-written builder for AArch64 TLS registers with optional second register. Important symbols/config: `create_feature_aarch64_tls`, mandatory `tpidr`, optional `tpidr2`, runtime parameter `count` with assertion `count >= 1`. Dependencies/integration: used when target descriptions must reflect one or two TLS system registers. Risks/study: optional register count is caller-driven, so mismatches between discovered hardware and emitted description would desynchronize register layouts.

## `sources/binutils-gdb/gdb/features/alpha-core.xml`
Purpose: canonical Alpha core target-description schema. Important symbols/config: enum `dyn_rm_enum`, flags `fpcr_flags`, integer registers, FP registers, `fpcr`, `pc`, unnamed reserved slot, and `unique` PALcode slot. Dependencies/integration: included by `alpha.xml` and compiled into `alpha.c`. Risks/study: one unnamed register preserves historic numbering; field comments explain Alpha-specific FPCR semantics that matter for UI decoding.

## `sources/binutils-gdb/gdb/features/alpha.c`
Purpose: generated compiled-in Alpha target description initializer. Important symbols/config: global `tdesc_alpha`, `initialize_tdesc_alpha`, explicit register numbers `0`-`66`, and reproduction of `alpha-core.xml` types/flags. Dependencies/integration: unlike small per-feature helpers, this builds a full `target_desc` object for direct use by GDB. Risks/study: any mismatch with the XML or native protocol numbering would be hard to spot because this is fully expanded generated code.

## `sources/binutils-gdb/gdb/features/alpha.xml`
Purpose: top-level Alpha target description that includes `alpha-core.xml`. Important symbols/config: `<target version="1.0">` with `xi:include`. Dependencies/integration: entry point for generation of the compiled description in `alpha.c`. Risks/study: this file is intentionally thin; the real ABI content lives in the included feature XML.

## `sources/binutils-gdb/gdb/features/arc/v1-aux.c`
Purpose: generated builder for ARC v1 auxiliary registers. Important symbols/config: `status32_type` bit layout plus registers `pc`, `status32`, `lp_start`, `lp_end`, `bta`. Dependencies/integration: complements ARC core registers with control-flow and status state. Risks/study: field packing differs from ARC v2, so version confusion would corrupt status decoding.

## `sources/binutils-gdb/gdb/features/arc/v1-aux.xml`
Purpose: XML source for ARC v1 auxiliary register schema. Important symbols/config: `status32_type` fields `H/E/A/AE/.../SE`, code-pointer typing for loop/branch registers. Dependencies/integration: authoritative source for generated builder and remote descriptions. Risks/study: short feature but version-specific semantics are encoded entirely by bit positions.

## `sources/binutils-gdb/gdb/features/arc/v1-core.c`
Purpose: generated builder for ARC v1 core register set. Important symbols/config: `r0`-`r25`, `gp/fp/sp`, `blink`, `lp_count`, `pcl`. Dependencies/integration: base ARC v1 register block to which auxiliary features are added. Risks/study: comments from XML about missing/reserved extension registers are absent here, so use XML for numbering rationale.

## `sources/binutils-gdb/gdb/features/arc/v1-core.xml`
Purpose: canonical ARC v1 core register schema. Important symbols/config: general registers, typed pointers, loop counter, read-only aligned `pcl`, and comments documenting omitted extension slots/reserved addresses. Dependencies/integration: source for generated C and target-description exchange. Risks/study: sparse reglist hides gaps in numbering; comments explain protocol compatibility constraints.

## `sources/binutils-gdb/gdb/features/arc/v2-aux.c`
Purpose: generated builder for ARC v2 auxiliary registers. Important symbols/config: wider `status32_type` field set including `RB`, `US`, `IE`, plus `pc`, `status32`, loop and branch target registers. Dependencies/integration: ARC v2 control/status companion to the core register feature. Risks/study: notable divergence from v1 is the `E` field width and extra status flags; consumers must not reuse v1 decoders.

## `sources/binutils-gdb/gdb/features/arc/v2-aux.xml`
Purpose: XML source for ARC v2 auxiliary register state. Important symbols/config: `status32_type` with v2-only bits `DZ/SC/ES/RB/AD/US/IE`. Dependencies/integration: feeds the generated C helper and remote feature schema. Risks/study: version skew here would show up as wrong flag names or widths in register views.

## `sources/binutils-gdb/gdb/features/arc/v2-core.c`
Purpose: generated builder for ARC v2 core register set. Important symbols/config: `r0`-`r25`, `gp/fp/sp`, `r30`, `blink`, `lp_count`, `pcl`. Dependencies/integration: base ARC v2 register layout used with v2 auxiliary feature. Risks/study: `r30` sits among special registers for historical reasons; that ordering is protocol-sensitive.

## `sources/binutils-gdb/gdb/features/arc/v2-core.xml`
Purpose: canonical ARC v2 core schema. Important symbols/config: explicit comments about `r30` historical placement, extension-core gaps, and read-only `pcl`. Dependencies/integration: source for generated C and for remote description publication. Risks/study: numbering/gap comments matter more than the raw reg list when debugging compatibility problems.

## `sources/binutils-gdb/gdb/features/arm/arm-core.c`
Purpose: generated builder for classic ARM core registers. Important symbols/config: `r0`-`r12`, `sp`, `lr`, `pc`, then forced `regnum = 25` for `cpsr`. Dependencies/integration: base ARM feature; historical `cpsr` placement preserves old packet layouts. Risks/study: the explicit jump to reg 25 is the key compatibility rule and is easy to miss in consumers.

## `sources/binutils-gdb/gdb/features/arm/arm-core.xml`
Purpose: canonical XML for ARM core register state. Important symbols/config: integer registers, pointer typing for `sp`/`pc`, comment explaining why `cpsr` is reg 25. Dependencies/integration: source for generated C and remote tdesc exchange. Risks/study: historical packet compatibility, not architectural purity, drives numbering.

## `sources/binutils-gdb/gdb/features/arm/arm-fpa.c`
Purpose: generated builder for legacy ARM FPA floating-point state. Important symbols/config: `regnum = 16`, registers `f0`-`f7` as `arm_fpa_ext`, plus `fps`. Dependencies/integration: inserted between ARM core `pc` and `cpsr` to match historic remote packet layout. Risks/study: legacy feature; numbering is the real reason it exists as a separate block.

## `sources/binutils-gdb/gdb/features/arm/arm-fpa.xml`
Purpose: XML source for ARM FPA state. Important symbols/config: explicit `f0` regnum 16 and comment documenting historical placement, plus `fps`. Dependencies/integration: canonical source for generated builder and protocol description. Risks/study: preserve numbering and placeholder expectations even if the hardware feature is obsolete.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-mve.c`
Purpose: generated builder for ARM M-profile MVE predicate/control state. Important symbols/config: flags type `vpr_reg` with fields `P0`, `MASK01`, `MASK23`, register `vpr`. Dependencies/integration: optional extension layered onto M-profile descriptions. Risks/study: `vpr` is modeled as structured flags, so bit accuracy matters for debugger visualization.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-mve.xml`
Purpose: XML source for MVE `vpr` register semantics. Important symbols/config: documented privileged/unprivileged field meanings. Dependencies/integration: feeds the generated C builder. Risks/study: comments carry ARMv8.1-M privilege semantics that are not obvious from field names alone.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.c`
Purpose: generated builder for ARM M-profile core layout that preserves unused FPA slots. Important symbols/config: core `r0`-`pc`, nine unnamed placeholder registers matching old FPA space, then `xpsr`. Dependencies/integration: compatibility variant used where packet numbering must reserve the classic FPA gap even though registers are unused. Risks/study: unnamed slack regs are intentional ABI padding; deleting them would renumber `xpsr`.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile-with-fpa.xml`
Purpose: XML source for the M-profile-with-FPA-compat layout. Important symbols/config: comment explicitly says “Slack for unused FPA registers”, `regnum="16"` on first placeholder, `xpsr` at 25. Dependencies/integration: authoritative explanation for the generated padding in the C file. Risks/study: treat unnamed regs as wire-format compatibility artifacts, not missing metadata.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile.c`
Purpose: generated builder for standard ARM M-profile core state without FPA padding. Important symbols/config: `r0`-`pc`, then forced `regnum = 25` for `xpsr`. Dependencies/integration: compact M-profile base feature for Cortex-M style targets. Risks/study: `xpsr` numbering still preserves historic layout assumptions.

## `sources/binutils-gdb/gdb/features/arm/arm-m-profile.xml`
Purpose: XML source for ARM M-profile core state. Important symbols/config: basic register set plus `xpsr` at reg 25. Dependencies/integration: feeds the generated C helper and remote descriptions. Risks/study: minimal feature, but `xpsr` regnum is the important non-obvious detail.

## `sources/binutils-gdb/gdb/features/arm/arm-m-system.c`
Purpose: generated builder for extra ARM M-profile system stack pointers. Important symbols/config: registers `msp` and `psp`, both `data_ptr`. Dependencies/integration: optional system-state extension layered onto M-profile base descriptions. Risks/study: simple feature, mostly useful as a numbering and naming extension.

## `sources/binutils-gdb/gdb/features/arm/arm-m-system.xml`
Purpose: XML source for ARM M-profile system stack pointers. Important symbols/config: `msp`, `psp`. Dependencies/integration: canonical source for the generated system extension. Risks/study: no special numbering; value lies in exposing both stack domains distinctly.

## `sources/binutils-gdb/gdb/features/arm/arm-secext.c`
Purpose: generated builder for ARM security-extension stack pointers. Important symbols/config: `msp_ns`, `psp_ns`, `msp_s`, `psp_s`. Dependencies/integration: optional extension that makes secure/non-secure stack state visible to GDB. Risks/study: naming conveys domain separation; wrong ordering would confuse secure-state inspection.

## `sources/binutils-gdb/gdb/features/arm/arm-secext.xml`
Purpose: XML source for ARM security-extension stack pointers. Important symbols/config: four `data_ptr` registers and comment explaining the split. Dependencies/integration: input to generated C and remote descriptions. Risks/study: small feature, but the secure/non-secure distinction is the reason it exists.

## `sources/binutils-gdb/gdb/features/arm/arm-tls.c`
Purpose: generated builder for ARM TLS state. Important symbols/config: single register `tpidruro`. Dependencies/integration: optional extension exposing the user-read-only thread pointer register. Risks/study: very small schema; correctness is mostly about register naming and pointer typing.

## `sources/binutils-gdb/gdb/features/arm/arm-tls.xml`
Purpose: XML source for ARM TLS register exposure. Important symbols/config: `tpidruro` as `data_ptr`. Dependencies/integration: feeds the generated helper and remote tdesc publication. Risks/study: no numbering complexity; it is an additive feature.

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv2.c`
Purpose: generated builder for ARM VFPv2 floating-point state. Important symbols/config: `d0`-`d15` as `ieee_double`, `fpscr`, grouped as `float`. Dependencies/integration: optional FP extension for ARM targets with 16 double registers. Risks/study: straight mapping; compare with VFPv3 for the main scaling difference.

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv2.xml`
Purpose: XML source for ARM VFPv2 state. Important symbols/config: 16 `d` registers and `fpscr`. Dependencies/integration: canonical source for the generated VFPv2 builder. Risks/study: very stable feature; main issue is selecting the correct VFP version.

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv3.c`
Purpose: generated builder for ARM VFPv3 state. Important symbols/config: `d0`-`d31` plus `fpscr`. Dependencies/integration: larger FP extension used on targets with 32 double registers. Risks/study: same structure as VFPv2 but doubled width in register count, so wrong feature selection misaligns later regnums.

## `sources/binutils-gdb/gdb/features/arm/arm-vfpv3.xml`
Purpose: XML source for ARM VFPv3 state. Important symbols/config: 32 double registers and `fpscr`. Dependencies/integration: source for generated C and remote target-description negotiation. Risks/study: as with VFPv2, the main compatibility concern is selecting the right feature set.

## `sources/binutils-gdb/gdb/features/arm/xscale-iwmmxt.c`
Purpose: generated builder for Intel XScale iWMMXt vector state on ARM. Important symbols/config: vectors `iwmmxt_v8u8/v4u16/v2u32`, union `iwmmxt_vec64i`, registers `wR0`-`wR15`, status/control regs `wCSSF`, `wCASF`, `wCGR0`-`wCGR3`. Dependencies/integration: optional vector extension layered onto ARM descriptions. Risks/study: old vendor-specific extension; union typing is the main ergonomic feature for register display.

## `sources/binutils-gdb/gdb/features/arm/xscale-iwmmxt.xml`
Purpose: XML source for XScale iWMMXt state. Important symbols/config: union `iwmmxt_vec64i`, 16 64-bit vector regs, 32-bit control regs in `vector` group. Dependencies/integration: authoritative source for the generated helper. Risks/study: architecture is niche; comments are sparse, so semantics mostly come from conventional register names.

## `sources/binutils-gdb/gdb/features/cskyv2-linux.c`
Purpose: generated builder for a large C-SKY ABI v2 Linux register description spanning integer, HI/LO, FP, vector, PC, PSR, and FP control registers. Important symbols/config: union `vec128`, regnum jumps to `36`, `40`, `89`, `121`, and `127`, registers `r0`-`r31`, `fr0`-`fr15`, `vr0`-`vr15`, `pc`, `psr`, `fid/fcr/fesr`, `usp`. Dependencies/integration: compiled target description for a non-feature-sliced architecture where numbering gaps matter. Risks/study: explicit regnum anchors are crucial; this is a good example of target descriptions encoding protocol history rather than purely contiguous logical layouts.

## `sources/binutils-gdb/gdb/features/cskyv2-linux.xml`
Purpose: XML source for C-SKY v2 Linux register state. Important symbols/config: same register blocks as the generated C, with vector union `vec128` and explicit regnums for key anchor registers. Dependencies/integration: authoritative schema used for generation and remote advertisement. Risks/study: large mixed register file; use the XML to understand numbering islands and heterogeneous register classes.

## `sources/binutils-gdb/gdb/features/feature_to_c.awk`
Purpose: AWK helper that converts text/XML files into C char arrays. Important symbols/config: `arrayname` variable, `_ord_` table, output as `static const char ...[]`, octal escaping for non-printables, explicit newline and NUL terminator. Dependencies/integration: called by `feature_to_c.sh` to embed XML builtins into C sources. Risks/study: assumes byte-wise text input and emits character literals; handling of quotes/backslashes is the critical logic to audit.

## `sources/binutils-gdb/gdb/features/feature_to_c.sh`
Purpose: shell wrapper that uses `feature_to_c.awk` to build a C source containing embedded XML feature arrays plus the `xml_builtin` lookup table. Important symbols/config: refuses to overwrite existing output, computes array names from basenames, emits `#include "xml-builtin.h"` and `{ basename, array }` pairs. Dependencies/integration: part of the target-description embedding toolchain, relying on AWK and predictable filename normalization. Risks/study: no temp-file/atomic-write logic and no overwrite support, so regeneration workflows must manage output paths carefully.

## `sources/binutils-gdb/gdb/features/i386/32bit-avx.c`
Purpose: generated builder for 32-bit x86 AVX high halves of YMM registers. Important symbols/config: registers `ymm0h`-`ymm7h`, each 128-bit `uint128`. Dependencies/integration: extends SSE/XMM state to model full 256-bit YMM registers via split lower/upper representation. Risks/study: only upper halves are described here; consumers must combine with SSE `xmm*` state.

## `sources/binutils-gdb/gdb/features/i386/32bit-avx.xml`
Purpose: XML source for 32-bit x86 AVX upper halves. Important symbols/config: feature `org.gnu.gdb.i386.avx`, `ymm0h`-`ymm7h`. Dependencies/integration: canonical source for generated AVX feature descriptions. Risks/study: the split-register design is the main point to remember.

## `sources/binutils-gdb/gdb/features/i386/32bit-avx512.c`
Purpose: generated builder for 32-bit x86 AVX-512 additions. Important symbols/config: vector type `v2ui128`, mask regs `k0`-`k7`, high halves `zmm0h`-`zmm7h`. Dependencies/integration: extends 32-bit x86 AVX state for AVX-512-capable targets. Risks/study: like AVX, it models only pieces above the lower XMM/YMM state, so composition across features is required.

## `sources/binutils-gdb/gdb/features/i386/32bit-avx512.xml`
Purpose: XML source for 32-bit x86 AVX-512 mask and ZMM-high state. Important symbols/config: `k0`-`k7`, vector `v2ui128`, `zmm0h`-`zmm7h`. Dependencies/integration: authoritative spec for generation and remote negotiation. Risks/study: this feature assumes the base SSE/AVX pieces are also present.

## `sources/binutils-gdb/gdb/features/i386/32bit-core.c`
Purpose: generated builder for 32-bit x86 core integer/segment/x87 state. Important symbols/config: `i386_eflags`, GPRs, segments, `st0`-`st7`, and x87 control/status registers. Dependencies/integration: base i386 description onto which Linux/SSE/AVX/segment extras are layered. Risks/study: combines integer and x87 legacy state in one block; fieldless EFLAGS bit 1 is intentionally present as an empty flag slot.

## `sources/binutils-gdb/gdb/features/i386/32bit-core.xml`
Purpose: XML source for 32-bit x86 core state. Important symbols/config: `i386_eflags`, integer/segment regs, x87 stack regs and control registers. Dependencies/integration: source for generation and remote target-description exchange. Risks/study: the presence of x87 state in the core feature is historical and affects numbering assumptions.

## `sources/binutils-gdb/gdb/features/i386/32bit-linux.c`
Purpose: generated builder for Linux-specific 32-bit x86 additions. Important symbols/config: vector `i386_tls_gdt_reg`, `orig_eax` at regnum 41, system regs `i386_tls_gdt_0..2`. Dependencies/integration: supplements the i386 core feature with syscall restart state and TLS GDT entries. Risks/study: explicit regnum 41 ties this to Linux ptrace/register ABI ordering.

## `sources/binutils-gdb/gdb/features/i386/32bit-linux.xml`
Purpose: XML source for Linux-specific 32-bit x86 register additions. Important symbols/config: `orig_eax`, TLS GDT vector type and three system registers. Dependencies/integration: authoritative source for the generated Linux extension. Risks/study: this is OS-specific, not architecture-generic; do not mix with non-Linux core descriptions without checking numbering.

## `sources/binutils-gdb/gdb/features/i386/32bit-segments.c`
Purpose: generated builder for 32-bit x86 segment-base extension state. Important symbols/config: `fs_base`, `gs_base`, both 32-bit `int`. Dependencies/integration: additive feature exposing base addresses not present in the old segment-selector core block. Risks/study: named as `int`, not pointer, reflecting wire format rather than stronger semantic typing.

## `sources/binutils-gdb/gdb/features/i386/32bit-segments.xml`
Purpose: XML source for 32-bit x86 segment-base registers. Important symbols/config: `fs_base`, `gs_base`. Dependencies/integration: source for generated segment extension. Risks/study: simple feature; ABI meaning is mostly in the names.

## `sources/binutils-gdb/gdb/features/i386/32bit-sse.c`
Purpose: generated builder for 32-bit x86 SSE/XMM state with richer vector typing. Important symbols/config: multiple vector aliases, union `vec128`, `i386_mxcsr` flags, `xmm0`-`xmm7`, `mxcsr`, and `regnum = 32`. Dependencies/integration: extends the core/x87 description with 128-bit SIMD state and MXCSR decoding. Risks/study: vector union shape influences pretty-printing; explicit regnum 32 preserves legacy packet placement.

## `sources/binutils-gdb/gdb/features/i386/32bit-sse.xml`
Purpose: XML source for 32-bit x86 SSE state. Important symbols/config: `vec128`, `i386_mxcsr`, `xmm0` regnum 32, `mxcsr` in `vector` group. Dependencies/integration: canonical source for generated SSE descriptions. Risks/study: comments are sparse; use field names and regnums to reason about protocol layout.

## `sources/binutils-gdb/gdb/features/i386/32bit-ssp.c`
Purpose: generated builder for 32-bit x86 user shadow stack pointer exposure. Important symbols/config: single `pl3_ssp` register typed as `data_ptr`. Dependencies/integration: optional CET-related extension to the i386 register file. Risks/study: tiny feature; naming ties it to privilege level 3 shadow stack state.

## `sources/binutils-gdb/gdb/features/i386/32bit-ssp.xml`
Purpose: XML source for 32-bit x86 `pl3_ssp`. Important symbols/config: feature `org.gnu.gdb.i386.pl3_ssp`, one 32-bit pointer register. Dependencies/integration: source for generated SSP extension. Risks/study: architectural context is not encoded beyond the name.

## `sources/binutils-gdb/gdb/features/i386/64bit-avx.c`
Purpose: generated builder for 64-bit x86 AVX high halves. Important symbols/config: `ymm0h`-`ymm15h`, each 128-bit. Dependencies/integration: extends 64-bit SSE state to full YMM width. Risks/study: same split-register model as 32-bit AVX; feature must be combined with lower XMM registers.

## `sources/binutils-gdb/gdb/features/i386/64bit-avx.xml`
Purpose: XML source for 64-bit x86 AVX upper-half state. Important symbols/config: `ymm0h`-`ymm15h`. Dependencies/integration: canonical source for generation and remote advertisement. Risks/study: correctness depends on consistent pairing with SSE features.

## `sources/binutils-gdb/gdb/features/i386/64bit-avx512.c`
Purpose: generated builder for extensive 64-bit x86 AVX-512 state, including extra XMM/YMM registers, opmask registers, and ZMM high halves. Important symbols/config: `vec128`, `v2ui128`, `xmm16`-`xmm31`, `ymm16h`-`ymm31h`, `k0`-`k7`, `zmm0h`-`zmm31h`. Dependencies/integration: layered on top of 64-bit SSE/AVX/core state to describe complete AVX-512-capable register files. Risks/study: this is one of the denser generated features; distinguishing whole registers (`xmm16+`) from upper halves (`ymm*h`/`zmm*h`) is essential.

## `sources/binutils-gdb/gdb/features/i386/64bit-avx512.xml`
Purpose: XML source for 64-bit x86 AVX-512 additions. Important symbols/config: same register groups as the C file, with `vec128` for extra XMM regs and `v2ui128` for ZMM-high chunks. Dependencies/integration: authoritative schema for the compiled/generated feature. Risks/study: combines several AVX-512 sub-concepts in one feature, so partial support would require careful target-side negotiation.

## `sources/binutils-gdb/gdb/features/i386/64bit-core.c`
Purpose: generated builder for 64-bit x86 core integer/segment/x87 state. Important symbols/config: `i386_eflags`, GPRs `rax`-`r15`, `rip`, segment regs, x87 stack/control state. Dependencies/integration: base AMD64 register description before Linux/SSE/AVX extras are appended. Risks/study: mixes 64-bit integer state with legacy 80-bit x87 state, reflecting protocol continuity rather than a modernized split.

## `sources/binutils-gdb/gdb/features/i386/64bit-core.xml`
Purpose: XML source for 64-bit x86 core state. Important symbols/config: same base register groups as the generated C, with `rip` as `code_ptr` and `eflags` as structured flags. Dependencies/integration: canonical source for generated core descriptions. Risks/study: empty EFLAGS bit 1 placeholder again preserves exact bit positions.

## `sources/binutils-gdb/gdb/features/i386/64bit-linux.c`
Purpose: generated builder for Linux-specific 64-bit x86 addition `orig_rax`. Important symbols/config: `regnum = 57`, register `orig_rax`. Dependencies/integration: supplements AMD64 core state for Linux syscall-stop semantics. Risks/study: tiny but protocol-sensitive because the regnum must match ptrace layout.

## `sources/binutils-gdb/gdb/features/i386/64bit-linux.xml`
Purpose: XML source for Linux-specific 64-bit x86 syscall register state. Important symbols/config: `orig_rax` at regnum 57. Dependencies/integration: authoritative source for generated Linux extension. Risks/study: no complexity beyond ABI numbering.

## `sources/binutils-gdb/gdb/features/i386/64bit-segments.c`
Purpose: generated builder for 64-bit x86 `fs_base`/`gs_base`. Important symbols/config: two 64-bit `int` registers. Dependencies/integration: additive segment-base feature on top of AMD64 core state. Risks/study: same note as 32-bit: semantic meaning is by name, not by stronger pointer typing.

## `sources/binutils-gdb/gdb/features/i386/64bit-segments.xml`
Purpose: XML source for 64-bit x86 segment-base registers. Important symbols/config: `fs_base`, `gs_base`. Dependencies/integration: source for generated segment feature. Risks/study: minimal and stable.

## `sources/binutils-gdb/gdb/features/i386/64bit-sse.c`
Purpose: generated builder for 64-bit x86 SSE/XMM state. Important symbols/config: vector aliases, union `vec128`, `i386_mxcsr`, `xmm0`-`xmm15`, `mxcsr`, and `regnum = 40`. Dependencies/integration: extends AMD64 core state with 16 XMM regs. Risks/study: the starting regnum anchors later AVX features; MXCSR flags are shared with 32-bit SSE.

## `sources/binutils-gdb/gdb/features/i386/64bit-sse.xml`
Purpose: XML source for 64-bit x86 SSE state. Important symbols/config: `xmm0` regnum 40, `vec128`, `i386_mxcsr`. Dependencies/integration: canonical source for generated SSE descriptions. Risks/study: same modeling pattern as 32-bit SSE but with twice the XMM register count.

## `sources/binutils-gdb/gdb/features/i386/64bit-ssp.c`
Purpose: generated builder for 64-bit x86 user shadow stack pointer state. Important symbols/config: `pl3_ssp` as 64-bit `data_ptr`. Dependencies/integration: optional CET/SSP extension for AMD64 target descriptions. Risks/study: tiny additive feature; main concern is matching hardware/OS support detection.

## `sources/binutils-gdb/gdb/features/i386/64bit-ssp.xml`
Purpose: XML source for AMD64 `pl3_ssp`. Important symbols/config: single 64-bit pointer register. Dependencies/integration: source for generated SSP description. Risks/study: simple feature with architecture-specific naming.

## `sources/binutils-gdb/gdb/features/i386/pkeys.c`
Purpose: generated builder for x86 protection key rights register state. Important symbols/config: single 32-bit `uint32` register `pkru`. Dependencies/integration: optional x86 feature layered into either 32-bit or 64-bit descriptions when PKU is present. Risks/study: no field decomposition is provided, so debugger consumers only get raw value unless other code interprets it.

## `sources/binutils-gdb/gdb/features/i386/pkeys.xml`
Purpose: XML source for x86 `pkru`. Important symbols/config: feature `org.gnu.gdb.i386.pkeys`, one `uint32` register. Dependencies/integration: source for generated PKU extension. Risks/study: intentionally minimal; semantics are external to the schema.

## `sources/binutils-gdb/gdb/features/i386/x32-core.c`
Purpose: generated builder for x32 ABI core state, reusing 64-bit GPR widths but with ABI-distinct typing choices. Important symbols/config: `i386_eflags`, `rax`-`r15`, `rip` typed as `uint64`, `rbp/rsp` typed as `int64`, plus segment and x87 state. Dependencies/integration: distinct target description for the x32 ABI, not interchangeable with ordinary AMD64 despite similar register widths. Risks/study: the typing differences from `64bit-core` are the key clue that this models an ABI variant; verify consumers do not assume `code_ptr/data_ptr` semantics from the normal 64-bit description.
