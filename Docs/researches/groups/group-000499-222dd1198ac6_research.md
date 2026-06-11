## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3a.s`
Purpose: ARM EABI attribute fixture with mostly low/legacy values (`arm7tdmi`, `softvfp`, Thumb-1 only, many ABI tags explicitly set). Role/deps: pairs with `attr-merge-3b.s` so `ld` can merge a dense `.ARM.attributes` set; study the exact tag numbers/strings because merge policy is tag-specific and easy to regress.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-3b.s`
Purpose: contrasting ARM attribute fixture with newer CPU/FPU features (`arm9e`, `neon`, ARM+Thumb-2, VFPv3/NEON, stricter ABI choices). Integration: merged against `3a` to test winner/conflict logic across many tags at once; risk is that numeric tag semantics are ABI-defined, so even “small” value changes alter expected diagnostics/output.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-4a.s`
Purpose: tests `Tag_also_compatible_with` alongside primary `Tag_CPU_arch=v4T`. Key symbols/config: raw compatibility payload `"\006\013"` plus FP-number-model/VFP-args tags. Role: compare with `4b` to verify that compatibility aliases can reconcile differing primary arch tags.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-4b.s`
Purpose: inverse side of the compatibility test, with `cortex-m1` / `Tag_CPU_arch=v6-M` and compatibility back to `v4T`. Integration: merged with `4a` to check whether bidirectional compatibility suppresses an otherwise hard arch mismatch; risk is the raw encoded compatibility blob is opaque and easy to mis-edit.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-5.s`
Purpose: minimal compatibility-string fixture. Key config: only `Tag_compatibility, 1, "gnu"`. Role: used where linker should preserve/compare vendor compatibility notes without unrelated noise.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-6a.s`
Purpose: small numeric-tag merge test on Cortex-A9 metadata. Key tags: `23=3`, `28=0`, `70=1`; role is to pair with `6b` and isolate merge behavior for just a few attributes, including tag 70.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-6b.s`
Purpose: companion to `6a`, differing mainly at attribute `28=3` and lacking tag 70. Study note: useful for pinpointing whether missing vs present attributes and conflicting numeric values merge cleanly or warn.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-7a.s`
Purpose: single-attribute fixture with raw tag `70=1`. Role: compare with `7b`, which names the same attribute symbolically, to ensure numeric and symbolic spellings produce equivalent metadata.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-7b.s`
Purpose: symbolic form of the tag-70 test (`Tag_MPextension_use, 1`). Integration: sanity-checks assembler/linker consistency between raw-number and named-attribute encodings.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-8a.s`
Purpose: arch/profile merge fixture for `armv6-m`. Key config: explicit `Tag_CPU_arch=11` and profile `'M'`. Role: compare with `8b` to exercise monotonic baseline/mainline M-profile merge rules.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-8b.s`
Purpose: companion with `armv8-m.base` (`Tag_CPU_arch=16`, profile `'M'`). Risk/study: tests whether linker accepts upgrade-style merges inside same profile family versus reporting incompatibility.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-9a.s`
Purpose: `armv7-m` arch/profile input. Role: merged with `9b` to probe whether `v7-M` and `v8-M Baseline` are considered merge-compatible merely because both are profile `M`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-9b.s`
Purpose: `armv8-m.base` side of the `9a` compatibility test. Study note: this isolates architecture/profile merge logic without extra ABI tags.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-arch-2a.s`
Purpose: real Thumb function object (`main`) built for Cortex-M4. Key symbol: `main` calls external `foo`; integration with `2b` checks how a modern CPU-marked object merges with a pre-v4 attribute object and how that affects call legality/stubs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-arch-2b.s`
Purpose: deliberately old/pre-v4 attribute fixture with a Thumb `foo`. Risk: `Tag_CPU_arch=0` plus `.thumb_func` is intentionally provocative; role is to verify linker attribute merging/diagnostics rather than code execution realism.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-div-0.s`
Purpose: single `Tag_DIV_use=0` attribute input. Role: used with siblings to test ARM divide-instruction capability merge precedence.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-div-1.s`
Purpose: `Tag_DIV_use=1` variant. Study note: compare output/warnings against `-0` and `-2` to understand compatible vs conflicting DIV-use states.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-div-2.s`
Purpose: `Tag_DIV_use=2` variant. Risk: exact meaning of state `2` is ABI-specific, so expectations hinge on linker’s ARM attribute table.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-1a.s`
Purpose: baseline hard-FP-capable Thumb function `foo` for merge tests. Key config: `cortex-m4`, `fpv4-sp-d16`; no explicit hard-FP-use tag, so assembler-derived attributes matter.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-1b.s`
Purpose: caller-side object with explicit `.eabi_attribute 27, 3` and `fpv5-d16`. Integration: links against `1a` to test how explicit HardFP-use state merges with inferred FPU capabilities and external call `bl foo`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-2a.s`
Purpose: same baseline callee pattern as `1a`, reused for a second hard-FP merge scenario. Study note: difference is entirely in companion object `2b`, so this isolates attribute-27 semantics.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-hardfp-use-2b.s`
Purpose: caller object with `.eabi_attribute 27, 2` instead of `3`. Role: contrasts with `1b` to show which HardFP-use combinations are mergeable and which should downgrade/warn.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-incompatiblea.s`
Purpose: compatibility-tag fixture with vendor string `"Random Toolchain Vendor"`. Integration: merged with `incompatibleb` to force a vendor-compatibility mismatch path.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-incompatibleb.s`
Purpose: companion compatibility-tag fixture using `"gnu"`. Risk/study: useful for tracing exactly when `ld` treats compatibility tags as fatal incompatibilities versus advisory notes.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-nosection-1a.s`
Purpose: minimal Thumb callee `foo` with no unusual sectioning. Role: links with `1b` to ensure attribute merging still works when inputs are otherwise ordinary text-only objects.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-nosection-1b.s`
Purpose: Thumb `_start` caller compiled for Cortex-M4 with FP unit. Integration: external `bl foo` exercises both symbol resolution and attribute merge behavior in a simple no-extra-section case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-unknown-1.s`
Purpose: unknown-attribute preservation test using raw attribute number `40`. Role: ensures linker ignores/retains unknown attributes predictably rather than mis-parsing them as new known tags.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-unknown-2.s`
Purpose: second unknown-attribute fixture using raw number `82`. Study note: two distinct unknown tags help catch accidental future reuse of one tag number in the assembler/linker tables.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-2.s`
Purpose: pure `.fpu vfpv2` attribute source. Role: contributes only VFP-arch metadata, useful for merge matrices without executable code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-3-d16.s`
Purpose: pure `.fpu vfpv3-d16` fixture. Study note: compare against `vfp-3.s` to see D16-subset handling.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-3.s`
Purpose: pure `.fpu vfpv3` fixture. Role: tests full VFPv3 capability merge versus D16-limited peers.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-4-d16.s`
Purpose: `.fpu vfpv4-d16` metadata-only input. Risk: VFP capability merge often interacts with HardFP-use and argument tags elsewhere.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-4-sp.s`
Purpose: `.fpu fpv4-sp-d16` single-precision-only fixture. Integration: distinguishes SP-only capability from full DP VFPv4.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-4.s`
Purpose: `.fpu vfpv4` full-capability fixture. Role: upper-end compare point for VFP merge ordering.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-5-sp.s`
Purpose: `.fpu fpv5-sp-d16` metadata fixture. Study note: useful for checking whether linker preserves SP-only distinction across v5.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-5.s`
Purpose: `.fpu fpv5-d16` fixture. Role: compares against `-5-sp` and armv8 FP fixtures to test feature progression.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-armv8-hard.s`
Purpose: armv8 FP fixture with explicit `Tag_ABI_HardFP_use, 3`. Integration: tests interaction between FPU selection and hard-FP-use tag, not just raw VFP arch.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfp-armv8.s`
Purpose: `.fpu fp-armv8` metadata-only source. Role: baseline armv8 FP capability without explicit hard-FP-use override.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-vfpv3xd.s`
Purpose: `.fpu vfpv3xd` fixture for the VFPv3 “xd” variant. Risk: uncommon mode, so it is valuable for catching table omissions in attribute merge code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-wchar-0.s`
Purpose: numeric EABI attribute fixture with `Tag_ABI_PCS_wchar_t=0` plus shared baseline tags. Role: compare with `-2` and `-4` to test wchar-size merge/conflict rules.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-wchar-2.s`
Purpose: same baseline as `wchar-0`, but `wchar_t` size tag is `2`. Study note: good minimal repro for ABI type-size incompatibility.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-wchar-4.s`
Purpose: `wchar_t` size `4` baseline, matching common GNU EABI defaults. Integration: often serves as the “normal” side of merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge.s`
Purpose: general baseline attribute object equivalent to the `wchar-4` case. Role: reusable reference object for multiple attribute-merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/bf.s`
Purpose: branch-future instruction test using `bf 2, bar`. Integration: relies on section placement comments (`.text` at `0x1000`, `.foo` far away) so linker must resolve or veneer the new ARMv8.1-M branch form correctly.

## `sources/binutils-gdb/ld/testsuite/ld-arm/bfcsel.s`
Purpose: exercises `bfcsel` plus ordinary labels/branches around it. Role: verifies relocation/relaxation of compound future-branch/select encodings to a far target in another section.

## `sources/binutils-gdb/ld/testsuite/ld-arm/bfl.s`
Purpose: tests `bfl 2, bar`, another future branch form. Study note: kept minimal so output differences come from linker handling, not surrounding code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/bfs-0.s`
Purpose: producer side for branch-future tests on `armv8.1-m.main`; contains `bf`, `bfcsel`, and `bfl` before a local `branch:` and external `target`. Role: links with `bfs-1.s` to check relocation resolution of these new instructions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/bfs-1.s`
Purpose: target definition side for `bfs-0.s`. Key symbol: global `target`/`_start` at same code location; integration is purely to satisfy future-branch relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/blank.s`
Purpose: intentionally empty input. Role: sentinel object for tests that need an additional file or need to verify linker behavior with zero-content inputs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/callweak-2.s`
Purpose: weak-call test on `armv6t2` in both ARM and Thumb states. Key symbol/config: weak undefined `bar`; integration checks how `ld` resolves `bl`/conditional `bleq` to weak undefineds when Thumb-2 features exist.

## `sources/binutils-gdb/ld/testsuite/ld-arm/callweak.s`
Purpose: similar weak-call test on older `armv6`. Study note: contrast with `callweak-2.s` to isolate architecture-dependent stub/relaxation differences.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse-implib.s`
Purpose: CMSE secure import-library fixture generator via `entry` macro. Key symbols: `__acle_se_*` pseudo-entry points, `VER`/`CHECK_ERRORS` conditionals; integration role is to validate which symbol/visibility/function-shape combinations should or should not produce SG import-library exports, with risks around exact naming/visibility rules.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse-veneers.s`
Purpose: comprehensive CMSE veneer-generation matrix using macros for type/visibility mismatches. Role: under normal mode it defines valid veneer and entry-function layouts; under `CHECK_ERRORS` it deliberately creates invalid visibility/type/section setups so linker diagnostics can be checked.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse_main.s`
Purpose: near-empty compiled CMSE main function with debug/CFI scaffolding. Integration: typically linked with secure-side objects to verify CMSE-specific linker behavior without functional code noise.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cmse_sec_debug.s`
Purpose: secure-entry function with rich DWARF/debug sections. Key symbol: `SecureLED_On` aliased to `__acle_se_SecureLED_On` and ending with `bxns lr`; role is to test that CMSE handling and secure-entry symbols do not break debug-section relocation/range emission.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-arm-target.s`
Purpose: ARM-state target function for Cortex-A8 branch/stub tests. Integration: paired with Thumb callers so linker can choose interworking stubs instead of Cortex-A8 erratum stubs where appropriate.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-far-1.s`
Purpose: creates a very large Thumb section with a `bl far_fn` followed by ~2MB padding. Role: forces long-call handling / far-branch behavior on Cortex-A8.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-far-2.s`
Purpose: second far-call layout with two external calls and nearby wide branches. Study note: mixes far-call and wide-branch patterns so the linker’s placement/veneer logic is exercised under denser code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-far-3.s`
Purpose: absolute symbol definitions for `far_fn`, `far_fn1`, `far_fn2`. Role: avoids real code and pins destination addresses so the linker must treat calls as out-of-range absolutes.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-b-plt.s`
Purpose: tiny layout crafted so a `b.w bar(PLT)` lands at a Cortex-A8 erratum-sensitive offset. Integration: checks whether PLT-directed branches receive the erratum workaround.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-b-rel.s`
Purpose: Thumb caller repeatedly branching to ARM `targetfn`. Role: verifies no Cortex-A8 stub is created when a normal Thumb-to-ARM interworking stub already solves the issue.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-b.s`
Purpose: self-branching wide `b.w` stressor using macros to place many candidate instructions at sensitive boundaries. Role: direct test of Cortex-A8 erratum workaround insertion for unconditional branches.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bcc-plt.s`
Purpose: conditional PLT-branch erratum test (`beq.w bar(PLT)`) with fixed instruction offsets. Risk: expected output depends on exact address layout, so even padding edits are dangerous.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bcc-rel.s`
Purpose: conditional-branch-to-ARM-target test using `bmi.w targetfn`. Integration: like `fix-b-rel`, checks that interworking stubs take precedence over erratum-specific ones.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bcc.s`
Purpose: pure conditional self-branch erratum stressor with repeated `bcc.w 1b`. Role: validates workaround logic for conditional wide branches.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bl-plt.s`
Purpose: PLT call erratum test for `bl bar(PLT)` at sensitive offset. Integration: complements `b`/`bcc`/`blx` variants to cover each control-transfer encoding.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bl-rel.s`
Purpose: repeated `bl.w targetfn` from Thumb to ARM target. Study note: intended result is ordinary Thumb-to-ARM stubs, not extra Cortex-A8 fix stubs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-bl.s`
Purpose: self-recursive `bl.w 1b` layout to trigger the erratum workaround for link branches. Role: macro expansion gives many identically patterned sensitive sites.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx-bcond.s`
Purpose: combined test for conditional branches and `blx.w` to an ARM block separated by large padding. Integration: checks that both erratum paths work in one object and that mixed ARM/Thumb layout does not confuse stub generation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx-plt.s`
Purpose: PLT-like `blx bar` erratum fixture. Risk: because `blx` changes state, linker must juggle both erratum workarounds and interworking semantics.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx-rel.s`
Purpose: repeated `blx.w targetfn` layout to external ARM target. Role: covers relative BLX long-call/erratum path.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-blx.s`
Purpose: local ARM function `armfn` plus Thumb caller issuing many `blx.w armfn`. Integration: direct in-object interworking case for Cortex-A8 erratum handling.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-fix-hdr.s`
Purpose: minimal header-alignment case with `_start` aligned to 32 bytes and a `b.w _start`. Role: tests whether erratum scanning respects section/header alignment boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-arm/cortex-a8-thumb-target.s`
Purpose: Thumb-state target function for Cortex-A8 relative branch/call tests. Role: companion to callers that should not need ARM interworking stubs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/data-only-map.s`
Purpose: mixes code and raw `.word` encodings across named sections. Integration: used to verify mapping-symbol generation and disassembly classification for executable vs data-only regions after linking.

## `sources/binutils-gdb/ld/testsuite/ld-arm/eabi-hard-float.s`
Purpose: hard-float ABI marker object. Key config: `Tag_ABI_VFP_args=1`; role is to trigger float-ABI compatibility checks during link.

## `sources/binutils-gdb/ld/testsuite/ld-arm/eabi-soft-float.s`
Purpose: soft-float ABI marker companion (`Tag_ABI_VFP_args=0`). Study note: hard/soft pairs are classic fatal-incompatibility fixtures.

## `sources/binutils-gdb/ld/testsuite/ld-arm/emit-relocs1.s`
Purpose: simple branch reloc emitter with `b target` and `b target+16`. Role: checks `--emit-relocs` handling of branch relocations and addends.

## `sources/binutils-gdb/ld/testsuite/ld-arm/exec-got-1a.s`
Purpose: defines data object `foo` in `.data`. Integration: linked with `1b` to test executable GOT relocations against both a data symbol and `_start`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/exec-got-1b.s`
Purpose: `_start` loads words containing `foo(GOT)` and `_start(GOT)`. Role: verifies GOT reloc resolution in non-shared/executable ARM links.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-arm-arm.s`
Purpose: ARM-to-ARM far call beyond 32MB. Role: section placement comments force linker-generated stub insertion for an out-of-range `bl bar`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-arm-thumb.s`
Purpose: ARM-to-Thumb far call beyond 32MB. Integration: checks that long-branch logic also handles state change.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-cond-thumb-arm.s`
Purpose: conditional Thumb-to-ARM far branch test with two distances in one section. Study note: comment documents expectation of two possible stub styles, making this a good veneer-selection case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-data.s`
Purpose: far branch with intervening data section `.after`. Role: ensures stub insertion and section layout do not corrupt adjacent data-only regions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-group.s`
Purpose: multi-target far-call group from ARM caller into mixed Thumb/ARM functions. Integration: used with `group2/3/4` to test stub grouping and reuse across several destinations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-group2.s`
Purpose: additional caller section invoking `bar3/bar4/bar5`. Role: extends `farcall-group.s` so linker must share or place stubs across multiple input sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-group3.s`
Purpose: tiny caller for large-contribution insertion tests. Integration: paired with scripts/other inputs to verify stub insertion between oversized input contributions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-group4.s`
Purpose: single section with `0x2000000` bytes of padding before `bl bar`. Role: forces stub insertion before a large contribution instead of only between sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-missing-type-bad.s`
Purpose: Thumb callee `bad` intentionally lacks `.type`. Role: used to test how far-call stub logic behaves when target type/state metadata is missing.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-missing-type-main-undefweak.s`
Purpose: caller to weak undefined `bad` from Thumb entry `__start`. Study note: combines missing-type and undef-weak semantics, both of which affect stub choice.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-missing-type-main.s`
Purpose: same caller pattern without weak declaration. Role: contrasts with `undefweak` variant to isolate symbol-binding effects.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mix.s`
Purpose: ARM caller to five mixed-state far targets in one far section. Role: comprehensive mixed veneer-generation test.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mix2.s`
Purpose: same mixed targets but with calls split between `.text` and `.mytext`. Integration: checks whether stub placement/reuse works across multiple caller sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mixed-app.s`
Purpose: application-side half of mixed app/shared-library far-call tests. Key symbols: ARM and Thumb app functions plus a data reference; integration with `mixed-lib` objects stresses PLT, interworking, and far veneers in both directions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mixed-app2.s`
Purpose: variant of mixed-app adding a “mid distance” Thumb section. Role: exercises branch range thresholds where one call may need a short veneer and another a long one.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mixed-lib1.s`
Purpose: large shared-library text with ARM and Thumb exports/calls, including undef weak `app_func_weak`. Role: ensures PLT calls themselves may require long-branch stubs due to library size.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-mixed-lib2.s`
Purpose: second large library contribution defining `lib_func3`. Integration: extends distance/PLT pressure for mixed app/lib tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-section.s`
Purpose: far ARM call to a non-typed, non-global section symbol `bar`. Role: negative test that should error because linker cannot legally veneer to `STT_SECTION`-style destinations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb-arm-short.s`
Purpose: Thumb-to-ARM call within 4MB. Study note: expected to need no veneer, so it is the near-range control for `farcall-thumb-arm.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb-arm.s`
Purpose: Thumb-to-ARM far call beyond 4MB, with one additional nearer call after padding. Integration: verifies simultaneous generation of long and short/interworking stubs in one section.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb-thumb-m-no-profile-a.s`
Purpose: Thumb M-profile caller with only `Tag_CPU_arch=11` set, no profile tag. Role: linked with `-b` to check Thumb-to-Thumb veneers for v6-M when profile metadata is incomplete.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb-thumb-m-no-profile-b.s`
Purpose: callee `myfunc` in `.foo` for the no-profile test. Risk: missing profile info can affect linker’s assumption about available branch encodings.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb-thumb.s`
Purpose: far Thumb-to-Thumb BL beyond 4MB. Role: canonical Thumb veneer test.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb2-purecode-consecutive-veneer.s`
Purpose: purecode Thumb-2 section test with consecutive far calls to `bar` and `baz`. Integration: verifies veneers inserted into purecode sections respect special section flags and can appear back-to-back.

## `sources/binutils-gdb/ld/testsuite/ld-arm/farcall-thumb2-purecode.s`
Purpose: single purecode Thumb-2 far call. Role: simpler control for the consecutive-veneer case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-main-m.s`
Purpose: Thumb FDPIC main executable fixture with PLT, GOT, GOTFUNCDESC, GOTOFFFUNCDESC, and FUNCDESC relocations. Integration: pairs with `fdpic-shared-m.s`; risks center on preserving `r9` as FDPIC/GOT base across calls.

## `sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-main.s`
Purpose: ARM-state version of the same FDPIC executable logic. Study note: compare instruction/relocation shape against `-m` to understand ARM vs Thumb FDPIC codegen.

## `sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-shared-m.s`
Purpose: Thumb FDPIC shared-library side defining `my_shared_func1/2/3`. Role: validates FDPIC PLT calls from shared code while preserving `r9`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/fdpic-shared.s`
Purpose: ARM-state companion to `fdpic-shared-m.s`. Integration: together with `fdpic-main.s` it covers ARM FDPIC descriptor relocations end to end.

## `sources/binutils-gdb/ld/testsuite/ld-arm/fix-arm1176.s`
Purpose: simple interworking call from Thumb `_start` in `.foo` to ARM `func_to_branch_to`. Role: regression fixture for ARM1176 linker fixups/stubs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/gc-thumb-lib.s`
Purpose: data-only library object defining `foo`. Integration: linked with `gc-thumb.s` to check whether GC keeps referenced data when address calculations appear in Thumb code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/gc-thumb.s`
Purpose: Thumb section using `movw/movt` relocations against `foo-.`. Role: tests `--gc-sections` and relocation scanning for Thumb code in a split section.

## `sources/binutils-gdb/ld/testsuite/ld-arm/gc-unwind.s`
Purpose: GC-sections test with EHABI unwind tables and handler data. Key symbols: `my_pr`, `my_foo`, `my_eh`; role is to ensure unwind references keep `.data.eh` alive but not unrelated `.data.foo`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/gcdfn.s`
Purpose: small exported function `gcdfn` calling hidden `hidfn(PLT)`. Integration: used in GC / hidden-symbol / PLT reachability tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-alu-bad-2.s`
Purpose: negative ALU group-reloc case using `#:sb_g0:(bar)` with a synthetic `bar=foo+0x1234`. Role: linker should reject impossible/invalid grouped SB-relative encoding.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-alu-bad.s`
Purpose: negative PC-relative ALU group-reloc case carefully arranged for a specific offset. Risk/study: comment warns layout is delicate; edits can invalidate the intended failure mode.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldc-bad-2.s`
Purpose: negative grouped `ldc` SB-relative relocation case. Integration: combines `sb_g0_nc` and `sb_g1` to ensure linker range checking catches invalid split encodings.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldc-bad.s`
Purpose: negative grouped `ldc` PC-relative case with `bar+4`. Role: demonstrates failure when section placement makes the second group overflow even though a nearby layout would pass.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldr-bad-2.s`
Purpose: negative grouped `ldr` PC-relative case. Integration: similar to `ldc-bad`, but on ordinary load relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldr-bad.s`
Purpose: negative grouped `ldr` SB-relative case with synthetic offset symbol. Role: confirms linker validates grouped SB-relative load formation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldrs-bad-2.s`
Purpose: negative grouped `ldrd` PC-relative case. Study note: `ldrd` has tighter encoding constraints than `ldr`, so it needs its own failure fixture.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs-ldrs-bad.s`
Purpose: negative grouped `ldrd` SB-relative case. Role: companion to the PC-relative version.

## `sources/binutils-gdb/ld/testsuite/ld-arm/group-relocs.s`
Purpose: master positive test for grouped ARM relocations across ALU/LDR/LDRD/LDC and PC-relative vs SB-relative modes. Key study point: comments document exact intended instruction offsets and section placements, making this file the reference for how multi-group relocations should encode and range-split.

## `sources/binutils-gdb/ld/testsuite/ld-arm/hidfn.s`
Purpose: hidden function definition `hidfn`. Integration: callee for PLT/GC tests where symbol visibility should suppress or alter dynamic relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-1.s`
Purpose: basic ARM GNU IFUNC fixture. Key macros: `define` makes `%gnu_indirect_function`; `test_relocs` emits call/data/GOT/GOTOFF/GOT_PREL references. Role: verifies linker treatment of local/global/hidden IFUNCs and `__irel_start/__irel_end` tables.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-10.s`
Purpose: large ARM/Thumb direction matrix for IFUNCs, including local, external, hidden, and mixed-state symbol names. Integration: tests PLT branches, direct branches, GOT/GOT_PREL, and data references for many naming/direction combinations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-11.s`
Purpose: IFUNC GOT/GOT_PREL test with defined and hidden ARM/Thumb resolvers. Role: narrower than `ifunc-10`, focusing on indirect-data relocations rather than calls.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-12.s`
Purpose: like `11`, but also stores direct data addresses of IFUNCs in `.data`. Study note: exercises whether address-taken IFUNC symbols get canonical values/relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-13.s`
Purpose: partial-definition variant where some referenced IFUNCs (`f2/f2t`) are only declared, not defined. Role: tests external IFUNC resolution paths.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-14.s`
Purpose: IFUNC direct `symbol - .` relocation fixture. Risk: PC-relative math on IFUNCs is unusual and historically error-prone.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-15.s`
Purpose: IFUNC absolute `.word symbol` relocation fixture. Integration: companion to `14`, differing only in relocation form.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-16.s`
Purpose: absolute-address IFUNC fixture with all symbols defined. Role: positive counterpart to partial-definition cases.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-17.s`
Purpose: Thumb IFUNC application-side fixture using PLT call and GOT reference. Integration: likely paired with a DSO to test IFUNC handling in shared-library style links.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-2.s`
Purpose: mixed ARM/Thumb IFUNC relocation test including direct calls, branches, equality branches, literal pool references, and `movw/movt` address materialization. Study note: good reference for every major relocation class an IFUNC can touch.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-3.s`
Purpose: PLT/GOT/GOT_PREL plus data-section absolute/PC-relative IFUNC references, with global/hidden/protected variants. Role: checks visibility-sensitive dynamic relocation decisions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-4.s`
Purpose: full direction/visibility matrix like `10`, but all IFUNCs defined locally and both ARM/Thumb callers present. Integration: broad regression net for stateful IFUNC symbol resolution.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-5.s`
Purpose: simpler ARM IFUNC call/GOT test without explicit PLT syntax. Role: checks default call relocation behavior to IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-6.s`
Purpose: ARM+Thumb IFUNC test with globals and hiddens, plus `__irel_start/end` data. Study note: focuses on ARM/Thumb caller state more than data-reference breadth.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-7.s`
Purpose: minimal PLT/data IFUNC test with one hidden and one default-visible IFUNC. Role: compact regression for visibility handling.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-8.s`
Purpose: reduced matrix version of `ifunc-4` covering only local and hidden IFUNC families. Integration: useful when narrowing failures in the bigger matrix.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-9.s`
Purpose: IFUNC test with some functions provided externally (`f2` from `ifunc-3.so`). Role: explicitly exercises shared-object supplied IFUNC references.

## `sources/binutils-gdb/ld/testsuite/ld-arm/ifunc-gdesc.s`
Purpose: combines IFUNC PLT call with TLS descriptor sequences in ARM mode. Role: stresses coexistence of IFUNC and TLS-desc relocations in one object; risk is resolver/descriptor relocation ordering.

## `sources/binutils-gdb/ld/testsuite/ld-arm/jump-reloc-veneers-cond.s`
Purpose: conditional Thumb branch from `_start` to `dest` in another section, where `dest` itself contains a call. Integration: tests veneer generation for jump relocations on conditional branches.

## `sources/binutils-gdb/ld/testsuite/ld-arm/jump-reloc-veneers.s`
Purpose: unconditional `b.w dest` cross-section veneer test. Role: simpler control for the conditional variant.

## `sources/binutils-gdb/ld/testsuite/ld-arm/jump19.s`
Purpose: Thumb-2 JUMP19 relocation test using `beq.w bar` over 64KB of padding. Role: checks large-range conditional branch relocation, especially with weak target `bar`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/long-plt-format.s`
Purpose: minimal `bl foo(PLT)` fixture. Integration: used to inspect emitted long-PLT entry format rather than code behavior.

## `sources/binutils-gdb/ld/testsuite/ld-arm/main.s`
Purpose: simple `_start` calling hidden `hidfn(PLT)`. Role: companion to `hidfn.s` in visibility/PLT tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/mixed-app.s`
Purpose: application-side mixed ARM/Thumb caller set for library-call tests. Integration: paired with `mixed-lib.s` to exercise interworking and symbol resolution across executable/DSO boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-arm/mixed-lib.s`
Purpose: library-side mixed ARM/Thumb exports plus data object `data_obj`. Role: callee/provider half for `mixed-app.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/movw-merge.s`
Purpose: tests `movw/movt` relocations to merged string-section symbol `.LC0` from both ARM and Thumb code. Role: verifies mergeable-string dedup does not break high/low 16-bit relocation pairing.

## `sources/binutils-gdb/ld/testsuite/ld-arm/movw-shared-1.s`
Purpose: single ARM `movw` lower16 relocation against `a`. Integration: paired with shared-link tests for MOVW/MOVT dynamic relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-arm/movw-shared-2.s`
Purpose: ARM `movt` upper16 relocation against `b`. Role: companion to `-1`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/movw-shared-3.s`
Purpose: Thumb `movw` lower16 relocation against `c`. Study note: Thumb encoding path differs from ARM even when semantic relocation is similar.

## `sources/binutils-gdb/ld/testsuite/ld-arm/movw-shared-4.s`
Purpose: Thumb `movt` upper16 relocation against `d`. Integration: completes the ARM/Thumb lower/upper test matrix.

## `sources/binutils-gdb/ld/testsuite/ld-arm/non-contiguous-arm.s`
Purpose: four separate ARM code sections calling one another. Role: tests placement/stub behavior when executable regions are mapped non-contiguously by linker scripts/regions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/non-contiguous-arm7.s`
Purpose: data-address literal load from a large BSS symbol `MY_BUF`. Integration: used to verify non-contiguous memory-region placement and literal relocation correctness on ARM7.

## `sources/binutils-gdb/ld/testsuite/ld-arm/pcrel-shared.s`
Purpose: shared-link regression for cross-section PC-relative `movw/movt + add pc` relocations. Key symbol: hidden `symbol` in `.data`; role is to ensure `ld -shared` does not emit bogus dynamic relocs/TEXTRELs for such cases.

## `sources/binutils-gdb/ld/testsuite/ld-arm/pie-bind-locally-a.s`
Purpose: PIE/local-binding test referencing `_start(GOT)` from text. Integration: linked with `pie-bind-locally-b.s` to inspect when local symbols bind through GOT vs directly.

## `sources/binutils-gdb/ld/testsuite/ld-arm/pie-bind-locally-b.s`
Purpose: data relocation containing direct `_start` address. Role: companion object to exercise PIE-local binding and relocation relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/preempt-app.s`
Purpose: executable-side preemption test where app defines Thumb `lib_func1` that should preempt shared-library ARM symbol of same name. Study note: specifically checks cross-state symbol preemption.

## `sources/binutils-gdb/ld/testsuite/ld-arm/protected-data.s`
Purpose: protected data symbol `var` plus Thumb accessor using GOT. Role: tests how protected data is addressed in PIC-like sequences; risk is that protected symbols sometimes incorrectly go through dynamic relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/rel32-reject-pie.s`
Purpose: data `R_ARM_REL32` against a non-global in PIE context. Role: negative test that such relocation should be rejected.

## `sources/binutils-gdb/ld/testsuite/ld-arm/rel32-reject.s`
Purpose: data `R_ARM_REL32` against external `ext_global`. Integration: negative non-PIE/shared rejection case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/reloc-boundaries.s`
Purpose: literal boundary expressions for byte/short relocation range checks. Role: verifies that max/min signed/unsigned addends at exact boundaries are accepted.

## `sources/binutils-gdb/ld/testsuite/ld-arm/rodata-merge-map1.s`
Purpose: first mergeable-rodata contribution expected to create a `$d` mapping symbol. Role: baseline for mapping-symbol behavior across merged string sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/rodata-merge-map2.s`
Purpose: fully mergeable second contribution. Study note: expected to generate no extra mapping symbol, catching nameless-symbol regressions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/rodata-merge-map3.s`
Purpose: partially merged third contribution. Role: checks that partial merging also avoids harmful redundant mapping symbols.

## `sources/binutils-gdb/ld/testsuite/ld-arm/script-type.s`
Purpose: defines ARM function, object, and Thumb function with explicit `.type`. Integration: used with linker-script symbol/type tests to ensure script-created references do not alter symbol kinds.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-cannot-fix-far-ldm.s`
Purpose: negative STM32L4xx erratum case where some `ldm.w` patterns cannot be safely rewritten. Role: linker should warn and leave unsafe instruction unchanged rather than emitting a wrong fixup.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-cannot-fix-it-block.s`
Purpose: negative erratum case for `ldm` inside a non-final IT-block slot. Study note: branch-based rewrites are illegal there, so this checks conservative failure.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-fix-all.s`
Purpose: positive STM32L4xx erratum matrix for LDM/VLDM/VPOP forms with access width <= 8 words. Role: broad coverage of rewrite families from plain loads to VFP loads.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-fix-it-block.s`
Purpose: positive IT-block detection matrix where `ldm` is in the only legal rewrite position. Integration: validates IT-pattern parsing as much as rewrite generation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-fix-ldm.s`
Purpose: exhaustive documented matrix of LDM/LDMDB/POP rewrite cases for STM32L4xx linker fixups. Study note: comments encode the rewrite algorithm and register-list partitions; this is the key reference file for that erratum implementation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-fix-vldm-dp.s`
Purpose: double-precision VLDM/VPOP rewrite coverage for the same STM32L4xx fixup family. Role: ensures 8-word chunk splitting works for `d` registers.

## `sources/binutils-gdb/ld/testsuite/ld-arm/stm32l4xx-fix-vldm.s`
Purpose: single-precision VLDM/VPOP rewrite coverage using `s` registers. Integration: companion to the DP variant.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb-b-lks-sym.s`
Purpose: Thumb `b extFunc` to a linker-script-provided symbol. Role: ensures linker does not rewrite branch form incorrectly when target is script-defined.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb-bl-lks-sym.s`
Purpose: Thumb `bl extFunc` to a linker-script symbol. Study note: specifically guards against erroneous transformation into immediate `blx`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb-entry.s`
Purpose: minimal Thumb entry point on `armv4t`. Role: smoke test for setting Thumb entry addresses/symbol bits.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb-plt.s`
Purpose: Thumb function `bar` calling `foo(PLT)`. Integration: used to inspect/generated Thumb PLT entries and call sequences.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb-rel32.s`
Purpose: Thumb object containing several `REL32`-style data references to `bar` and `_start`, including a Thumb-bit-adjusted one. Role: checks relocation computation with Thumb symbol semantics in data.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb1-adds-armv7-m.s`
Purpose: Thumb-1 `adds` relocation test on `armv7-m`, using upper/lower byte extraction operators against local and far symbols. Study note: compare with `thumb1-adds.s` to isolate architecture differences.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb1-adds.s`
Purpose: same `adds` relocation matrix on `armv6s-m`. Role: tests linker’s split-byte relocations for older Thumb-1 M-profile.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb1-bl.s`
Purpose: far Thumb-1 BL within supported range. Role: control case showing plain Thumb-1 BL works without veneer.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb1-movs-armv7-m.s`
Purpose: Thumb-1 `movs` relocation matrix on `armv7-m`. Integration: complements `adds` tests with another split-immediate encoding.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb1-movs.s`
Purpose: Thumb-1 `movs` relocation matrix on `armv6s-m`. Role: older-arch companion.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-b-interwork.s`
Purpose: Thumb-2 `b.w` to an ARM function in another section. Role: validates linker-generated interworking branch veneers.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl-as-thumb1-bad.s`
Purpose: Thumb-1 BL whose offset is legal only for Thumb-2. Role: linker should synthesize a stub instead of mis-encoding.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl-bad.s`
Purpose: Thumb-2 BL with oversize offset. Integration: standard out-of-range veneer test for Thumb-2 calls.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl-blx-interwork.s`
Purpose: dense interworking matrix for `blx.w` to ARM and `bl.w` to various Thumb alignments/distances. Study note: comments mark gas-accepted-but-meaningless patterns, so this file is also documenting assembler/linker contract limits.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl-undefweak.s`
Purpose: Thumb-2 call to undefined weak `bar`. Role: in shared-library links this should route via PLT rather than resolve to zero incorrectly.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl-undefweak1.s`
Purpose: ARM-state variant of the undefined-weak BL test. Integration: contrasts ARM and Thumb behavior.

## `sources/binutils-gdb/ld/testsuite/ld-arm/thumb2-bl.s`
Purpose: positive Thumb-2 BL with range only Thumb-2 supports. Role: control case against the bad/veneer variants.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-app.s`
Purpose: TLS relocation matrix from an application object: GD, LDM/LDO, IE, and LE models. Key symbols: `app_gd`, `app_ld`, `app_ie`, `app_le`; role is to validate application-side TLS relocation selection and relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-descrelax-be32.s`
Purpose: extensive TLS descriptor relaxation test for big-endian ARM BE32, in both ARM and Thumb code. Role: compares manually relaxed IE/LE sequences against `.tlsdescseq` forms that linker should relax automatically.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-descrelax-be8.s`
Purpose: same TLS-desc relaxation matrix for BE8. Study note: endianness can affect literal layout and relocation interpretation, so separate fixtures matter.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-descrelax-v7.s`
Purpose: TLS-desc relaxation matrix for `armv7-a`. Integration: architecture-specific counterpart to generic/BE tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-descrelax.s`
Purpose: generic TLS-desc relaxation matrix. Key study value: documents the canonical ARM/Thumb TLS descriptor call sequence and its relaxed IE/LE equivalents.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-descseq.s`
Purpose: canonical `.tlsdescseq` sequence examples in ARM and Thumb modes for `lib_gd2`. Role: verifies assembler/linker tag the sequence correctly for relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdesc-got.s`
Purpose: GOTDESC/TLSDESC emission test for local, global, and external TLS symbols. Role: ensures linker emits correct descriptor GOT entries depending on symbol binding/visibility.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdesc-neg.s`
Purpose: negative-addend TLS descriptor test in ARM and Thumb modes. Risk: negative addends in GOTDESC relocations are easy to mishandle.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdesc-nlazy.s`
Purpose: non-lazy TLS descriptor call form with one local variable. Role: checks descriptor relocation generation without extra ARM/Thumb complexity.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdesc.s`
Purpose: general TLS descriptor call examples in ARM and Thumb, including symbol-as-register-name edge case `r0`. Study note: verifies both named symbols and oddly named TLS objects coexist with relocation syntax.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdierelax.s`
Purpose: TLS GD-to-IE relaxation candidate with `_start` present. Role: ensures executable links relax global-dynamic access when allowed.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdierelax2.s`
Purpose: combined TLSDESC and GOTTPREL references for same symbol. Integration: checks linker can relax one form while preserving the other.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-gdlerelax.s`
Purpose: GD-to-LE relaxation candidate for a local TLS symbol. Role: simplest executable relaxation case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-lib-loc.s`
Purpose: shared-library local TLS descriptor access. Study note: local TLS in DSOs has different relaxation/legality than executables, so this isolates it.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-lib.s`
Purpose: library-side classic TLS GD/LDM/LDO relocations. Role: companion to `tls-app.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-local-static.s`
Purpose: Thumb-1 local-static TLS reference using `var(tlsgd)` in data. Role: regression for TLS relocation acceptance on old Thumb targets.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-longplt-lib.s`
Purpose: library fixture combining ARM/Thumb TLSDESC calls in `.text` and `.foo`. Integration: used with `tls-longplt.s` to force long PLT entries for TLS descriptor resolvers.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-longplt.s`
Purpose: main-side long-PLT TLS descriptor test, including weak undefined TLS symbol `udefw`. Risk: combines TLSDESC, long PLT, weak binding, and mixed ARM/Thumb sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-mixed.s`
Purpose: mixed classic TLS GD and TLS descriptor access in one function. Role: checks linker handles both models simultaneously without over-relaxing one because of the other.

## `sources/binutils-gdb/ld/testsuite/ld-arm/tls-thumb1.s`
Purpose: Thumb-1-compatible TLS descriptor sequences using unary `+symbol(tlscall)` syntax. Study note: old Thumb encodings need separate coverage from Thumb-2/ARM forms.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unresolved-1.s`
Purpose: unresolved GOT reference fixture (`foo(GOT)`). Role: negative test for undefined-symbol handling in GOT relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unresolved-2.s`
Purpose: unresolved `sb_g0` group-reloc reference to `foo`. Integration: negative grouped-relocation undefined-symbol case.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-1.s`
Purpose: EHABI unwind-table test where one text section lacks unwind info. Role: linker should synthesize a `cantunwind` entry for that section.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-2.s`
Purpose: unwind test where the last text section already has unwind info. Role: linker should append only the terminating `cantunwind` entry.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-3.s`
Purpose: multi-section unwind ordering test with one unwound section before and one after a no-unwind section. Study note: checks section order affects synthesized unwind table layout correctly.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-4.s`
Purpose: advanced unwind-table merge case with out-of-line entries, mergeable entries, and a final `cantunwind`. Role: validates table compaction/merging across sections.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-5.s`
Purpose: smallest unwind fixture with a single function and no trailing sections. Role: control case for EHABI output generation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-mix1.s`
Purpose: defines `__aeabi_unwind_cpp_pr0` and a function using VFP unwind saves. Integration: paired with `unwind-mix2.s` to check mixed personality routines.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-mix2.s`
Purpose: second unwind personality fixture using `__aeabi_unwind_cpp_pr1`. Role: complements `mix1` for multi-personality handling.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-rel1.s`
Purpose: simple unwound `_start` function. Integration: paired with `unwind-rel2/3` to inspect emitted unwind relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-rel2.s`
Purpose: plain function `test` with no unwind directives. Role: companion no-unwind section for relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/unwind-rel3.s`
Purpose: final unwound function `end`. Integration: completes multi-object unwind relocation scenario.

## `sources/binutils-gdb/ld/testsuite/ld-arm/use-thumb-lib.s`
Purpose: ARM caller compiled from C that calls `lib_func2`. Role: used with Thumb library inputs to verify interworking call generation from compiler-produced prologue/epilogue code.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vfp11-fix-none.s`
Purpose: raw-word VFP11 sequence control case that should not trigger linker rewrite. Role: baseline for VFP11 erratum/fix tests.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vfp11-fix-scalar.s`
Purpose: scalar VFP11 erratum pattern (`fmacseq` then immediate load). Integration: linker should patch/insert fix if enabled.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vfp11-fix-vector.s`
Purpose: variant with an intervening `mov` before `flds`. Role: distinguishes vector/scalar or spacing-sensitive fixup conditions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vxworks1-lib.s`
Purpose: VxWorks PIC/shared-library style GOT/GOTT handling plus PLT calls to local/global/external functions. Role: tests VxWorks-specific GOT base protocol and TEXTREL expectations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vxworks1-lib.td`
Purpose: expected textual dump fragment asserting a `TEXTREL` entry. Integration: golden-output sidecar for `vxworks1-lib.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vxworks1.s`
Purpose: executable-side VxWorks calls to `foo`, `sexternal`, and branch to `sglobal`. Role: links against `vxworks1-lib.s` to test import/export model.

## `sources/binutils-gdb/ld/testsuite/ld-arm/vxworks2.s`
Purpose: trivial VxWorks start symbol. Role: minimal control object for VxWorks linker tests.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-1-all-optional-1.s`
Purpose: GNU object-attributes v2 fixture with optional subsections using `MERGE_AND` and `MERGE_ADD`. Role: pairs with `-2` to verify optional-subsection merge across numeric and string attributes.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-1-all-optional-2.s`
Purpose: companion optional-subsection attribute object with overlapping and distinct subsections. Study note: together with `-1`, tests both merge of same subsection and coexistence of disjoint optional subsections.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-1-mismatch-subsec-props-with-all-optional-1.s`
Purpose: negative fixture where subsection properties mismatch (`required` vs `optional`, `uleb128` vs `ntbs`). Role: linker should diagnose incompatible subsection metadata, not silently merge.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-mix-unknown-and-known-attr-known-subsection-1.s`
Purpose: known GNU subsections containing both known and unknown attribute tags. Role: paired with `-2` to ensure unknown tags are preserved/merged sanely inside known subsections.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-mix-unknown-and-known-attr-known-subsection-2.s`
Purpose: companion with different unknown tag numbers (`4` vs `3`). Study note: isolates unknown-tag accumulation behavior independent of known-tag semantics.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-mix-unknown-and-known-subsections-1.s`
Purpose: mix of known GNU subsections and private/unknown subsection names. Role: checks linker can merge known ones while carrying private ones forward without misclassification.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-mix-unknown-and-known-subsections-2.s`
Purpose: companion object with overlapping and additional private subsections. Risk: subsection-name identity, not just contents, drives merge behavior here.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-required-subsec-A-1.s`
Purpose: required GNU attribute subsection with fixed known values. Role: paired with `A-2` and `B` to test required-subsection compatibility.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-required-subsec-A-2.s`
Purpose: identical required-subsection companion. Integration: positive “same required subsection” case.

## `sources/binutils-gdb/ld/testsuite/ld-attributes/oav2-2-required-subsec-B.s`
Purpose: same required subsection name but different attribute values. Role: negative/diagnostic merge case.

## `sources/binutils-gdb/ld/testsuite/ld-auto-import/client.c`
Purpose: PE/COFF auto-import client exercising imported data, arrays, function pointers, and structs holding imported addresses. Key symbols: `var`, `foo`, `var2`, `func_ptr`, `xyz`, `const_xyz`; role is end-to-end validation that auto-import thunks make both reads and writes behave transparently.

## `sources/binutils-gdb/ld/testsuite/ld-auto-import/dll.c`
Purpose: DLL-side definitions for auto-import test data/functions. Integration: exports mutable globals and `func_ptr`; study note is that the client writes through multiple import paths, so this file supplies the authoritative storage.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-1.s`
Purpose: AVR CALL relaxation/property test with a single destination at fixed `.org`. Role: checks how linker updates instruction sizes/offsets after placement.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-2.s`
Purpose: same idea with multiple labeled call sites. Integration: validates consistent propagation across several relocations in one section.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-3.s`
Purpose: CALL relaxation boundary with `.align 3` before destination. Role: alignment-sensitive shrink/retain decision test.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-4.s`
Purpose: similar AVR propagation/alignment case with `.align 2`. Study note: compare against `-3` to isolate alignment effect.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-5.s`
Purpose: smallest alignment variant (`.align 1`). Role: completes alignment matrix.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-6.s`
Purpose: mix of `jmp` and `rjmp` to same target around alignment. Role: tests relaxation interplay of absolute and relative branches.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-7.s`
Purpose: call/prologue/branch layout with `brsh` loop and aligned padding. Role: regression case for address propagation through mixed control flow.

## `sources/binutils-gdb/ld/testsuite/ld-avr/avr-prop-8.s`
Purpose: self-jumping/calling function with a relative branch loop. Integration: dense relaxation/properties stressor.

## `sources/binutils-gdb/ld/testsuite/ld-avr/lds-mega.s`
Purpose: AVR mega-device `lds/sts` relocation test with absolute SRAM addresses and commons. Role: ensures linker encodes large-address LDS/STS correctly on mega architecture.

## `sources/binutils-gdb/ld/testsuite/ld-avr/lds-tiny.s`
Purpose: AVR tiny-device `lds` encoding test. Study note: tiny cores use different instruction availability/encodings from mega.

## `sources/binutils-gdb/ld/testsuite/ld-avr/per-function-debugline.s`
Purpose: multi-function AVR assembly with separate text sections and debug line info. Role: checks linker preserves/combines per-function debug-line associations under sectioned code.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr13402.s`
Purpose: minimal multiple-call fixture for an old AVR PR. Role: likely checks relaxation/stub behavior when several labels alias successive empty functions.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr20789.s`
Purpose: stores text-label difference `L1-L2` in `.data`. Role: verifies AVR relocation handling of cross-section label subtraction.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-1.s`
Purpose: tests symbol size/zero-size handling around a nonzero symbol in text. Role: regression for `.size` computation under relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-2.s`
Purpose: more elaborate size-before/after-align testcase with several alias symbols. Study note: alignment happening after `.size` directives is the core edge case.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-3.s`
Purpose: alignment plus trailing symbol after multiple jumps. Role: tests whether relaxation changes symbol nonzeroness/size unexpectedly.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-4.s`
Purpose: symbol size defined after alignment following two `nop`s. Integration: companion to earlier PR21404 cases.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-5.s`
Purpose: underscore-prefixed variant of PR21404 symbol-size test. Role: covers target naming conventions.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-6.s`
Purpose: same logic as `-2` but without global directives. Study note: tests local-symbol path.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-7.s`
Purpose: local-symbol version of `-3`. Role: complements global case.

## `sources/binutils-gdb/ld/testsuite/ld-avr/pr21404-8.s`
Purpose: local-symbol version of `-4`. Role: final coverage for local/global symmetry.

## `sources/binutils-gdb/ld/testsuite/ld-avr/region_overflow.s`
Purpose: tiny `.text` payload used with a restrictive linker script to trigger region overflow. Role: data content is irrelevant; placement size is the test.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax-02.s`
Purpose: multiple AVR functions with some `jmp dest` candidates in the middle. Role: checks that relaxation and function/symbol sizes stay coherent across many symbols.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax-03.s`
Purpose: compact control version where three `jmp end_label` may relax. Integration: easier-to-read single-function counterpart to `relax-02`.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax-elf-flags-a.s`
Purpose: minimal object to participate in ELF-flag propagation tests. Role: paired with `-b`.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax-elf-flags-b.s`
Purpose: second minimal object for ELF-flag propagation. Study note: linker’s merged machine/relax flags are the real subject, not code.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax-insn-at-range-boundary.s`
Purpose: exact-boundary `jmp` relaxation test with 4094-byte spans. Role: verifies linker neither over-relaxes nor misses relaxations at off-by-one thresholds.

## `sources/binutils-gdb/ld/testsuite/ld-avr/relax.s`
Purpose: base AVR relaxation regression storing `L2-L1` in data. Role: relaxation must update both instruction and dependent data relocation correctly.

## `sources/binutils-gdb/ld/testsuite/ld-avr/wraparound-range-boundary.s`
Purpose: `rjmp` at wraparound boundary after 4096 bytes of padding. Study note: catches range math bugs near signed displacement limits.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/bar.s`
Purpose: simple eBPF function `bar`. Integration: callee for `foo.s` / call relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/call-2.s`
Purpose: eBPF invalid-ish `call bar + 0x1` relocation test. Role: checks linker handling of call addends.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/call-3.s`
Purpose: defines `bar` and `main` in same eBPF text section with a normal `call bar`. Role: positive control for BPF call relocation.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/foo.s`
Purpose: main eBPF caller to external `bar`. Integration: linked with `bar.s` for basic cross-object call resolution.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/reloc-data.s`
Purpose: eBPF data-relocation test across `.string`, `.quad`, and `.word`. Role: checks linker can relocate both 64-bit and 32-bit data references.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/reloc-insn-external.s`
Purpose: single external `lddw %r1, bar + 4` instruction relocation. Role: verifies addended 64-bit instruction relocation.

## `sources/binutils-gdb/ld/testsuite/ld-bpf/reloc-insn64.s`
Purpose: local-symbol `lddw` against data symbol `y`. Role: positive 64-bit instruction relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-bar.cc`
Purpose: secondary C++ TU for constructor/destructor/linker-init tests around class `Foo`. Key functions: `f()` returns a temporary, `g()` exercises copy/assignment; integration with `cdtest-main.cc` checks static init order and copy semantics survive linking.

## `sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-foo.cc`
Purpose: implementation of verbose `Foo` class with static counter, copy/assign/dtor logging, and `init_foo` trap. Role: core instrumentation for C++ constructor/destructor/linker-init regression tests; risk is behavior depends on runtime init ordering, which is exactly what the test probes.

## `sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-foo.h`
Purpose: shared declaration of `Foo` and constants like `FOO_MSG_LEN`/`FOOLISH_NUMBER`. Integration: keeps TUs aligned on layout; the static `len` and `foos` counter are part of ABI/state being tested.

## `sources/binutils-gdb/ld/testsuite/ld-cdtest/cdtest-main.cc`
Purpose: main program asserting static/automatic `Foo` counts and guarding against accidental `__init_start` execution. Role: top-level validation that linker/runtime initialization order is correct.

## `sources/binutils-gdb/ld/testsuite/ld-checks/asm.s`
Purpose: tiny object with text/data/lcomm content for linker “checks” tests. Role: baseline input for size/overflow/script diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-checks/over.s`
Purpose: small text payload for overflow/region-limit checks. Integration: used with scripts that deliberately under-allocate output space.

## `sources/binutils-gdb/ld/testsuite/ld-checks/over2.s`
Purpose: second overflow fixture with both `_start` and `_main`. Role: covers entry-symbol naming variants.

## `sources/binutils-gdb/ld/testsuite/ld-cris/comref1.s`
Purpose: CRIS common-symbol reference matrix using direct, GOT, and PLT forms for commons `c1/c2/c3`. Role: tests how common symbols participate in PIC relocation types.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-1.s`
Purpose: defines exported CRIS function `dsofn`. Integration: reused by several include-based DSO visibility/version tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-1b.s`
Purpose: versioned-export variant of `dso-1.s`, adding `expfn@@TST2` and versioned `_init`. Role: checks symbol versioning of both functions and init symbols.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-1c.s`
Purpose: hidden-visibility variant of `dso-1.s`. Integration: used to compare relocation output when callee is hidden.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-2.s`
Purpose: CRIS caller using `dsofn:GOTPLT16` and `dsofn:GOTPLT`. Role: tests GOTPLT relocations toward a DSO function.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-2b.s`
Purpose: hidden-visibility variant of `dso-2.s`. Study note: hidden functions should often avoid PLT indirection.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-3.s`
Purpose: visibility-override test referencing `expfn/expobj` through GOTOFF/PLTG/PLT. Role: ensures visibility declarations in the referencing TU affect relocation choice.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dso-4.s`
Purpose: function-local hidden declaration before `dsofn:GOTOFF` reference. Role: checks in-function visibility change handling.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsofn4g.s`
Purpose: single `dsofn4:GOT` reference. Integration: tiny helper for dsov32 GOT tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsofnf.s`
Purpose: function loading `dsofn:GOT` through memory. Role: tests GOT memory-reference relocation form.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsofnf2.s`
Purpose: same as `dsofnf.s` plus direct `move.d dsofn,$r2`. Study note: mixes PIC and absolute reference forms.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsofng.s`
Purpose: plain `dsofn:GOT` reference. Role: minimal GOT relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsov32-1.s`
Purpose: v32 CRIS PLT-call test to `dsofn`. Role: verifies `bsr dsofn:PLT` generation.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsov32-2.s`
Purpose: v32 CRIS mixed GOT16 + PLT call using `lapc _GLOBAL_OFFSET_TABLE_`. Integration: PIC call/data test in one function.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsov32-3.s`
Purpose: direct `bsr dsofn` test. Role: contrasts with explicit `:PLT` case.

## `sources/binutils-gdb/ld/testsuite/ld-cris/dsov32-4.s`
Purpose: local-function call control case. Study note: should not require PLT or dynamic indirection.

## `sources/binutils-gdb/ld/testsuite/ld-cris/euwref1.s`
Purpose: weak-symbol reference matrix on CRIS using direct/GOT/PLT forms. Role: checks undefined-weak behavior across relocation classes.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdref1.s`
Purpose: external-object/function direct GOT/PLT references. Integration: baseline for exported dynamic symbol access.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdref2.s`
Purpose: function-form wrapper around `expobj2/expfn2` GOT/PLT references. Role: same concepts as `expdref1`, but with symbol aliases/weakness from `expdyn2.s`.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdref3.s`
Purpose: direct absolute references to `expobj2` and `expfn2`. Study note: contrasts with GOT/PLT-indirected forms.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdref4.s`
Purpose: data object initialized with address of `expobj2`. Role: tests dynamic relocation placement in data.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdyn1.s`
Purpose: defines global object `expobj` and function `expfn`. Integration: provider side for many CRIS DSO/export tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdyn1w.s`
Purpose: weak-definition variant of `expdyn1.s`. Role: checks export/relocation behavior with weak globals.

## `sources/binutils-gdb/ld/testsuite/ld-cris/expdyn2.s`
Purpose: alternate export fixture where public names are weak aliases to hidden canonical definitions. Study note: useful for alias/weak export resolution bugs.

## `sources/binutils-gdb/ld/testsuite/ld-cris/globsym1ref.s`
Purpose: single data reference to `globsym1`. Role: helper for stabs/symbol-warning tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/globsymw1.s`
Purpose: CRIS stabs warning-symbol malformed case. Role: ensures linker/debug readers do not choke on incomplete warning stabs at file end.

## `sources/binutils-gdb/ld/testsuite/ld-cris/globsymw2.s`
Purpose: valid stabs warning-symbol construct for `globsym1`. Integration: positive counterpart to `globsymw1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-cris/got7.s`
Purpose: generates seven GOT-referenced globals via macros. Role: capacity/ordering test for GOT allocation.

## `sources/binutils-gdb/ld/testsuite/ld-cris/gotrel1.s`
Purpose: local-symbol `GOTOFF` reference. Role: minimal local GOT-relative relocation test.

## `sources/binutils-gdb/ld/testsuite/ld-cris/gotrel2.s`
Purpose: weak undefined GOT load. Role: checks GOT entry behavior for undefined weak symbols.

## `sources/binutils-gdb/ld/testsuite/ld-cris/hiddef1.s`
Purpose: hidden-definition reuse of `dso-1.s`. Integration: helper for hidden symbol DSO tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/hidrefgotplt1.s`
Purpose: hidden symbol `dsofn:GOTPLT` memory reference. Role: checks whether GOTPLT is still emitted for hidden callee.

## `sources/binutils-gdb/ld/testsuite/ld-cris/init.s`
Purpose: defines `_init`. Role: included into versioning/init export tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/locref1.s`
Purpose: local GOTOFF refs to `expfn` and `expobj`. Role: baseline for local reference relocation form.

## `sources/binutils-gdb/ld/testsuite/ld-cris/locref2.s`
Purpose: weak-declared version of `locref1.s`. Study note: weak binding can change whether relocation remains local.

## `sources/binutils-gdb/ld/testsuite/ld-cris/locref3.s`
Purpose: local-function absolute address stored in data. Role: regression for runtime relocation creation in PIC/PIE when symbol is local/static.

## `sources/binutils-gdb/ld/testsuite/ld-cris/move-1.s`
Purpose: trivial CRIS text with `moveq`. Role: smoke input for linker/arch checks.

## `sources/binutils-gdb/ld/testsuite/ld-cris/noglob1.s`
Purpose: direct reference to current location `.`. Role: linked with scripts/tests concerned with non-global symbol treatment.

## `sources/binutils-gdb/ld/testsuite/ld-cris/noov.s`
Purpose: absolute data references with large positive offsets to `__Edata` and `__Sdata`. Role: verifies no bogus overflow is reported for legal absolute additions.

## `sources/binutils-gdb/ld/testsuite/ld-cris/pcrelcp-1.s`
Purpose: CRIS explicit `.reloc` matrix for `R_CRIS_32_PCREL` in text/data/data2, with versioned alias `x`. Study note: strong reference file for relocation copy/duplication behavior.

## `sources/binutils-gdb/ld/testsuite/ld-cris/pic-gc-72.s`
Purpose: hidden-export include of `dso-2.s` plus a `GOT16` reference. Role: GC/PIC interaction test.

## `sources/binutils-gdb/ld/testsuite/ld-cris/pic-gc-73.s`
Purpose: similar to `72`, but also defines `dsofn` locally. Integration: checks GC and visibility when section both references and defines symbols.

## `sources/binutils-gdb/ld/testsuite/ld-cris/pv32.s`
Purpose: mixed local/external call/data reference matrix for CRIS v32. Role: exercises PLT-like and absolute relocations in one compact file.

## `sources/binutils-gdb/ld/testsuite/ld-cris/stabs1.s`
Purpose: CRIS stabs debug-info edge case with trailing empty-file stabs record. Role: regression for BFD/a.out stabs parsing.

## `sources/binutils-gdb/ld/testsuite/ld-cris/start1.s`
Purpose: minimal CRIS `_start` valid for common_v10_v32. Role: arch smoke test.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-commx.s`
Purpose: declares TLS common symbol `x`. Role: helper input for CRIS TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-dso-tpoffgotcomm1.s`
Purpose: CRIS DSO TLS common-symbol access using `TPOFFGOT` and `TPOFFGOT16`. Role: tests IE-model access to TLS commons.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-dtpoffdx.s`
Purpose: debug-section `dtpoffd x` relocation. Role: checks TLS debug relocations, not executable code.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-dtprelm.s`
Purpose: DTPREL16 reference to TLS object `x` with parameterized extra object `z`. Study note: macro parameter `r` changes TLS layout size for range/merge testing.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-e-tpiecomm1.s`
Purpose: executable TLS IE access to TLS commons `foo/bar`. Role: contrasts with DSO/common and LE cases.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-e-tpoffcomm1.s`
Purpose: executable TLS LE access to TLS commons via `TPOFF`. Role: simplest common-symbol LE case.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-err-55.s`
Purpose: negative TLS GDGOTREL with addend `+42` against `tls128`. Role: expected error path for invalid/addended TLS relocation usage.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-err-56.s`
Purpose: same negative case but with `tls128` actually defined by include. Integration: ensures failure is about relocation form, not missing symbol.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-err-62.s`
Purpose: negative `TPOFFGOT` with addend `+42`. Role: IE-model invalid-addend diagnostic test.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gc-71.s`
Purpose: hidden TLS include of `tls-ld-4.s`. Integration: helper for GC vs TLS DTPREL references.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gc-76.s`
Purpose: mixes normal GOT reference and TLS DTPREL references in separate sections. Role: tests GC of non-TLS data while preserving live TLS-referencing text.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gd-1.s`
Purpose: `GDGOTREL16` TLS global-dynamic relocation test. Role: smallest CRIS GD fixture.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gd-2.s`
Purpose: `GDGOTREL` 32-bit variant. Integration: pairs with `-1`.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gd-3.s`
Purpose: `x:GD` relocation form. Study note: tests full GD sequence entry, not just GOT offset materialization.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gdgotrelm.s`
Purpose: macro-generated repeated `GDGOTREL16` cases over many TLS objects. Role: scale/capacity test for GD GOT entries.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-gottprelm.s`
Purpose: macro-generated repeated `TPOFFGOT16` cases. Role: analogous scale test for IE GOT entries.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-hx.s`
Purpose: hidden global TLS object `x`. Integration: provider for hidden-symbol TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-hx1x2.s`
Purpose: hidden global TLS objects `x1/x2`. Role: multi-symbol hidden TLS provider.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ie-10.s`
Purpose: 32-bit `TPOFFGOT` IE relocation test. Role: baseline IE model.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ie-11.s`
Purpose: two-symbol 32-bit IE relocation case. Integration: checks multiple GOT IE entries.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ie-8.s`
Purpose: 16-bit `TPOFFGOT16` IE relocation test. Role: short-range IE case.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ie-8e.s`
Purpose: executable-side `x:IE` relocation. Study note: direct IE form, not explicit GOT entry materialization.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ie-9.s`
Purpose: dual-symbol 16-bit IE test. Role: checks short IE relocation allocation for multiple vars.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ld-4.s`
Purpose: 16-bit `DTPREL16` local-dynamic relocation. Role: baseline LD model.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ld-5.s`
Purpose: dual-symbol `DTPREL16` case. Integration: multiple LD relocations in one function.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ld-6.s`
Purpose: 32-bit `DTPREL` local-dynamic case. Role: wide form counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ld-7.s`
Purpose: dual-symbol 32-bit LD case. Study note: completes matrix.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ldgd-14.s`
Purpose: `z:GDGOTREL16` against global TLS symbol `z`. Role: GD access to globally visible TLS object.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-ldgd-15.s`
Purpose: 32-bit `z:GDGOTREL` version. Integration: wide-form companion.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-le-12.s`
Purpose: local-exec `z:TPOFF` relocation. Role: baseline LE model for global TLS object.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-le-12s.s`
Purpose: short-form `TPOFF16` LE relocation. Study note: range-sensitive variant.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-le-13.s`
Purpose: two-symbol LE `TPOFF` case. Role: multiple LE relocations in one function.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-le-13s.s`
Purpose: two-symbol short-form LE case. Integration: short-range companion.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-legd-16.s`
Purpose: `z:GD` relocation with symbol naming typo in `.type` line (`tlsfn15`). Role: likely regression for robustness against symbol/type metadata oddities while testing GD on a globally defined TLS object.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-leie-19.s`
Purpose: LE-style `x:TPOFF` executable test. Role: probably used alongside IE cases to compare relaxation/output.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-local-54.s`
Purpose: local alias `x=tls128+42` plus included GD test. Role: verifies local aliases with addends feed TLS relocation code correctly.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-local-57.s`
Purpose: local alias `x=tls128` plus included GD test. Integration: simpler local-alias case.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-local-58.s`
Purpose: combines GD 32-bit and GD 16-bit local-alias tests. Role: checks both relocation widths on the same alias.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-local-59.s`
Purpose: combines GD and IE local-alias tests. Study note: useful to compare whether same aliased TLS symbol is accepted across models.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-tbss64.s`
Purpose: defines 64-byte TBSS object `gx`. Role: layout/alignment helper for TLS section-size tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-tprelm.s`
Purpose: parameterized `TPOFF16` test plus TLS objects `x` and `z`. Role: LE offset materialization with tunable layout.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-x.s`
Purpose: global TLS object `x`. Integration: common provider file for many CRIS TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-x1x2.s`
Purpose: global TLS objects `x1/x2`. Role: multi-symbol provider.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls-z.s`
Purpose: global TLS object `z`. Role: provider for LE/GD tests that distinguish symbol name from `x`.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls128.s`
Purpose: 128-byte local TLS block `tls128`. Integration: backing object for local-alias/addend error tests.

## `sources/binutils-gdb/ld/testsuite/ld-cris/tls128g.s`
Purpose: global version of `tls128`. Role: lets tests distinguish local vs global TLS symbol treatment.

## `sources/binutils-gdb/ld/testsuite/ld-cris/v32-ba-1.s`
Purpose: v32 CRIS `ba` branch-between-sections test. Role: checks linker resolves branch relocation across split text sections.

## `sources/binutils-gdb/ld/testsuite/ld-cris/v32-bin-1.s`
Purpose: CRIS `lapc`/`bsr` with absolute and external targets. Role: instruction-level relocation smoke test.

## `sources/binutils-gdb/ld/testsuite/ld-cris/weakhid.s`
Purpose: data object holding addresses of weak hidden, weak, and regular objects. Study note: tests how hiddenness interacts with weak undefined/defined symbol references in data relocs.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-abs32.s`
Purpose: CRX absolute 32-bit relocation via `loadb foo32, r1`. Role: instruction-relocation fixture.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-imm16.s`
Purpose: CRX immediate-16 relocation via `addw $foo16, ra`. Role: short-immediate relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-imm32.s`
Purpose: CRX immediate-32 relocation via `addd $foo32, r6`. Integration: wide-immediate companion.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-num16.s`
Purpose: CRX 16-bit data relocation. Role: verifies `.word` relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-num32.s`
Purpose: CRX 32-bit data relocation. Role: `.long` relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-num8.s`
Purpose: CRX 8-bit data relocation. Study note: byte-sized relocations are easy overflow cases.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-regrel12.s`
Purpose: CRX reg-relative 12-bit relocation. Role: tests addressing-mode relocation encoding.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-regrel22.s`
Purpose: CRX indexed reg-relative 22-bit relocation. Integration: more complex addressing form.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-regrel28.s`
Purpose: CRX reg-relative 28-bit relocation via bit op. Role: wide offset addressing case.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-regrel32.s`
Purpose: CRX full-width reg-relative 32-bit relocation. Role: maximal-width memory reference.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel16.s`
Purpose: CRX PC-relative 16-bit branch relocation. Role: branch target is local label `foo16`.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel24.s`
Purpose: CRX PC-relative 24-bit compare-and-branch relocation. Integration: nontrivial branch encoding.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel32.s`
Purpose: CRX full-width PC-relative branch. Role: simplest 32-bit branch relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel4.s`
Purpose: CRX tiny 4-bit relative branch. Study note: edge-case small-displacement relocation.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel8-cmp.s`
Purpose: CRX compare-and-branch 8-bit relative relocation. Role: encoding-specific short branch case.

## `sources/binutils-gdb/ld/testsuite/ld-crx/reloc-rel8.s`
Purpose: plain 8-bit relative branch relocation. Role: shortest branch form test.

## `sources/binutils-gdb/ld/testsuite/ld-csky/data.s`
Purpose: CSKY load/store to external `word1` using byte/half/word variants. Integration: linked with `data_section.s` to verify data relocations across width-specific instructions.

## `sources/binutils-gdb/ld/testsuite/ld-csky/data_section.s`
Purpose: defines `word0` and `word1` in `.data`. Role: provider for CSKY data access tests.

## `sources/binutils-gdb/ld/testsuite/ld-csky/emit-relocs-1a.s`
Purpose: CSKY `--emit-relocs` test with mergeable string/data sections and data relocations back into them. Study note: good coverage for relocations to merged sections, self-references, and addends.

## `sources/binutils-gdb/ld/testsuite/ld-csky/emit-relocs-1b.s`
Purpose: companion mergeable-section contributor with overlapping strings/data values. Role: lets linker merge content while still needing to report relocations.

## `sources/binutils-gdb/ld/testsuite/ld-csky/got.s`
Purpose: CSKY PIC/GOT/PLT function accessing `var1`, `var2`, and calling `bar`. Key symbol/config: explicit GOTPC sequence around `gb`; role is a canonical CSKY GOT/PLT example.

## `sources/binutils-gdb/ld/testsuite/ld-csky/hilo16.s`
Purpose: CSKY hi16/lo16 relocation pair materializing `long_symbol`. Role: tests linker splitting a full address across `movih`/`ori`.

## `sources/binutils-gdb/ld/testsuite/ld-csky/hilo16_symbol.s`
Purpose: absolute symbol provider `long_symbol=0xDEADBEEF`. Integration: deterministic target for hi16/lo16 relocation math.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-gd-v1.s`
Purpose: CSKY v1-style TLS GD call sequence around `__tls_get_addr`. Role: checks old ABI/codegen flavor.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-gd.s`
Purpose: CSKY standard TLS GD call sequence using GOTPC and PLT. Study note: reference implementation for GD model on CSKY.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-ie-v1.s`
Purpose: CSKY v1 IE-model TLS access using helper `__read_tp`. Role: checks GOTTPOFF sequence and TP addition.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-ie.s`
Purpose: standard CSKY IE-model TLS access. Integration: simpler modern counterpart to `-v1`.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-ld-v1.s`
Purpose: CSKY v1 TLS local-dynamic sequence (`TLSLDM32` + `TLSLDO32`). Role: old ABI flavor.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-ld.s`
Purpose: standard CSKY local-dynamic sequence using anchor symbol `.LANCHOR0`. Study note: demonstrates how LDM/LDO are paired on this target.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-le-v1.s`
Purpose: CSKY v1 local-exec TLS access via helper TP read and `var@TPOFF`. Role: LE-model old ABI case.

## `sources/binutils-gdb/ld/testsuite/ld-csky/tls-le.s`
Purpose: standard CSKY local-exec TLS access. Integration: simplest LE sequence.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/A-2.c`
Purpose: CTF type-merging input defining `struct A` with extra `wombat` member. Role: compared against `A.c` / `B*` / `C*` to test conflict vs merge in cyclic forward references.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/A.c`
Purpose: simpler `struct A` with only pointer to `struct B`. Integration: baseline type in cyclic CTF graph tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/B-2.c`
Purpose: `struct B` variant with extra `wombat` member and pointer to `struct C`. Role: conflict-rich companion in cyclic type-merging tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/B.c`
Purpose: simpler `struct B`. Role: baseline for `B-2.c`.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/C-2.c`
Purpose: `struct C` variant with extra `wombat` member. Integration: completes conflicting cyclic trio.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/C.c`
Purpose: simpler `struct C`. Role: baseline in cyclic merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/array-char-conflicting-1.c`
Purpose: typedef’d char-pointer array of length 10. Role: paired with `-2` to test CTF conflict detection for array bounds under same apparent semantic name.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/array-char-conflicting-2.c`
Purpose: conflicting array typedef of length 9. Study note: same element type, different count, so merge should detect non-equivalence.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/array-char.c`
Purpose: concrete `char *digits_names[10]` definition. Role: positive array-type emission case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/array-extern.c`
Purpose: external declaration of incomplete array `digits_names[]`. Role: tests CTF handling of incomplete extern arrays.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/array-int.c`
Purpose: concrete `int[10]` array definition. Integration: primitive-array type emission control.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/child-float.c`
Purpose: defines `struct child_float`. Role: child type for union tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/child-int.c`
Purpose: defines `struct child_int`. Role: sibling child type for union tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-1.c`
Purpose: TU with full definition of `struct B` and `struct A` pointing to it. Role: baseline for cross-TU forward-resolution tests.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-2.c`
Purpose: TU with only forward declaration of `struct B` before defining `struct A`. Integration: checks CTF can unify incomplete and complete views across TUs.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-conflicting-2.c`
Purpose: conflicting `struct A` definition (`int a` vs `long a`). Role: negative merge case for cross-TU type reconciliation.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-cyclic-1.c`
Purpose: TU defining cyclic `A`/`B` relation directly. Role: base cyclic cross-TU type graph.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-cyclic-2.c`
Purpose: second TU extending cyclic graph with `struct C`. Integration: tests multi-TU cyclic closure.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-cyclic-3.c`
Purpose: defines `struct A` with incomplete `struct B *`, plus `conflicty` as `A*`. Role: likely compared against `-4` to test name-based conflict in cycles.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cross-tu-cyclic-4.c`
Purpose: defines same `struct A` but also concrete `struct B`, and `conflicty` now `B*`. Study note: forces conflict on symbol-associated type names across TUs.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/cycle-1.c`
Purpose: single-file self/cross-referential struct cycle. Role: checks CTF emits recursive references without infinite recursion.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/data-func-1.c`
Purpose: stress test with 1000 global data objects of typedef `foo_t`, plus many function objects and an array of function pointers. Role: exercises large CTF type/object tables, string reuse, and function-signature dedup at scale.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/data-func-2.c`
Purpose: conflicting extern declarations against objects from `data-func-1.c`. Role: negative CTF merge case on object types/pointer-vs-scalar expectations.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-ctf-version-0.s`
Purpose: hand-crafted invalid CTF section with version `0`. Role: diagnostic test for header-version validation.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-ctf-version-2-unsupported-feature.s`
Purpose: version-2 CTF payload with unsupported feature set. Role: diagnostic path for “known version, unsupported contents”.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-ctf-version-f.s`
Purpose: invalid high CTF version `0xf`. Integration: another header validation case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-cttname-invalid.s`
Purpose: malformed CTF type-name index/value. Role: parser diagnostic for invalid type string references.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-cttname-null.s`
Purpose: malformed/null type-name case. Study note: distinguishes null from out-of-range string refs.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-cuname.s`
Purpose: invalid CTF CU-name string offset (`0xffffffff`). Role: header/string-table validation test.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-decompression-failure.s`
Purpose: CTF header claims compressed payload via flag `0x1`, but contents are uncompressed. Role: decompression-failure diagnostic.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-parlabel.s`
Purpose: malformed parameter-label offset in hand-crafted CTF. Role: parser robustness test.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-parname.s`
Purpose: malformed parameter-name offset (`0xffffffff`). Role: diagnostic case for function prototype strings.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-strlen-invalid.s`
Purpose: invalid string length/offset usage in CTF string table. Integration: low-level parser validation.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-unsupported-flag.s`
Purpose: unsupported CTF header flag `0x80`. Role: flag validation diagnostic.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/diag-wrong-magic-number.s`
Purpose: wrong CTF magic (`0xdff3`). Role: earliest header sanity-check path.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enum-2.c`
Purpose: reordered/week-style enum definition. Role: compared with other enum files to test name/value-set merge behavior.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enum-3.c`
Purpose: single-element enum with same semantic domain. Role: conflict/merge edge case for sparse enum sets.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enum-4.c`
Purpose: partly intersecting enum values/names (`Tuesday` overlaps, `Montag` differs). Study note: useful for testing whether CTF merges by enumerator sets or type names.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enum-forward.c`
Purpose: forward declaration of enum `vibgyor` used in function-pointer type. Role: incomplete-enum handling test.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enum.c`
Purpose: ordinary full enum definition. Role: baseline positive enum emission case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/enums.c`
Purpose: three enums with 9/10/11 elements and mixed signed values. Role: tests CTF enum encoding limits and signedness/range representation.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/forward.c`
Purpose: forward-declared struct pointer variable. Role: simplest incomplete-struct CTF emission case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/function.c`
Purpose: function with rich prototype (`char`, `int`, `float`, `void*`, function pointer). Role: positive function-type/signature emission case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/nonrepresentable-1.c`
Purpose: uses `complex int`, which classic CTF cannot represent directly. Role: ensures unsupported types are handled/omitted gracefully.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/nonrepresentable-2.c`
Purpose: caller-side use of same nonrepresentable type. Integration: pairs with `-1` for cross-TU behavior around omitted/unrepresentable types.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/nonrepresentable-member.c`
Purpose: struct with vector-size members, some printable and some not. Role: tests partial representation of structs containing nonrepresentable members.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/slice.c`
Purpose: bit-field struct, including enum bit-field. Role: checks CTF bit-field width/offset encoding.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/super-sub-cycles.c`
Purpose: large nested/cyclic struct graph (`A/B/C/D/X/Y/Z`). Study note: stress test for transitive recursion handling in CTF dedup.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/typedef-int.c`
Purpose: typedef alias of `int`. Role: baseline typedef emission.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/typedef-long.c`
Purpose: typedef alias of `long`. Role: companion type-width case.

## `sources/binutils-gdb/ld/testsuite/ld-ctf/union-1.c`
Purpose: union of pointers to `child_int`/`child_float`. Role: positive union emission tied to child-struct files.

## `sources/binutils-gdb/ld/testsuite/ld-cygwin/testdll.c`
Purpose: Cygwin DLL writing to imported executable global `global_a` and calling back `exewrite`. Role: regression for auto-import/export of data between EXE and DLL.

## `sources/binutils-gdb/ld/testsuite/ld-cygwin/testdll.def`
Purpose: DEF file exporting `dllwrite`. Integration: controls explicit DLL export table for `testdll.c`.

## `sources/binutils-gdb/ld/testsuite/ld-cygwin/testexe.c`
Purpose: executable side defining `global_a`, exporting `exewrite`, and importing `Sleep` to ensure kernel thunks exist. Role: validates DLL-to-EXE data mutation and minimal startup correctness.

## `sources/binutils-gdb/ld/testsuite/ld-cygwin/testexe.def`
Purpose: DEF file exporting `exewrite` and `global_a DATA`. Role: required so DLL can import executable symbols.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/linktest-001.s`
Purpose: D10V data symbol provider `bar`. Integration: linked with `linktest-002.s` to test address relocation into `ldi`.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/linktest-002.s`
Purpose: D10V text referencing data symbol `bar`. Role: basic cross-section relocation test.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/regression-001.s`
Purpose: regression for old linker crash involving `.global .data`. Study note: the odd directive is the whole point.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/reloc-001.s`
Purpose: D10V short PC-relative branch relocation test (`brf0f.s foo`). Role: control-flow relocation smoke test.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/reloc-005.s`
Purpose: D10V 18-bit PC-relative branch test (`bra.l foo`). Role: long-branch relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/reloc-009.s`
Purpose: variant of short PC-relative branch with leading `nop`. Role: checks offset computation depends on instruction location as expected.

## `sources/binutils-gdb/ld/testsuite/ld-d10v/simple.s`
Purpose: minimal D10V `_start`. Role: smoke/link sanity input.

## `sources/binutils-gdb/ld/testsuite/ld-discard/exit.s`
Purpose: defines `.data.exit` and `.text.exit` content. Role: input for section-discard script tests.

## `sources/binutils-gdb/ld/testsuite/ld-discard/extern.s`
Purpose: references discarded `data`/`text` from live sections including `.debug_info`. Role: tests how linker handles references into discarded sections.

## `sources/binutils-gdb/ld/testsuite/ld-discard/start.s`
Purpose: live `_start` referencing `data`/`text` expected from other objects. Integration: companion to discard tests.

## `sources/binutils-gdb/ld/testsuite/ld-discard/static.s`
Purpose: like `extern.s` but symbols are local/static. Role: checks discard behavior without globals.

## `sources/binutils-gdb/ld/testsuite/ld-discard/zero-range.s`
Purpose: `.debug_ranges` referring to a `.text.exit` label. Role: tests zeroing or cleanup of range entries when target section is discarded.

## `sources/binutils-gdb/ld/testsuite/ld-discard/zero-rel.s`
Purpose: `.debug_info` absolute references into a discardable text section. Role: companion to zero-range, but for direct relocs.

## `sources/binutils-gdb/ld/testsuite/ld-dynamic/export-dynamic-symbol.s`
Purpose: defines common entry aliases and secondary symbol `bar`. Role: used to inspect which symbols are exported under `--export-dynamic`.

## `sources/binutils-gdb/ld/testsuite/ld-dynamic/foo.s`
Purpose: minimal `foo` symbol provider. Integration: companion to export-dynamic tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/anno-sym.s`
Purpose: tests hidden annobin-style NOTYPE symbol plus code/data ref to `foo`. Role: ensures linker copes with leading-dot hidden metadata symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/attributes.s`
Purpose: tiny ELF object for generic attribute/script tests. Role: baseline symbol-bearing file.

## `sources/binutils-gdb/ld/testsuite/ld-elf/begin.c`
Purpose: `.init_array` producer referencing external `foo`. Role: tests constructor array ordering/start handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/beginwarn.c`
Purpose: same as `begin.c` but also emits `.gnu.warning.foo`. Integration: checks warning sections coexist with init-array references.

## `sources/binutils-gdb/ld/testsuite/ld-elf/changelma.s`
Purpose: 16 bytes of text only. Role: payload for linker-script LMA-change tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/check-ptr-eq.c`
Purpose: helper function comparing two function pointers at runtime. Role: avoids compiler constant-folding in symbol-version/indirection tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data1.s`
Purpose: defines global object `foo` in `.rodata`. Integration: linked with common-symbol tests to see whether a common is overridden by real data definition.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data2.s`
Purpose: defines common `foo` and stores its address in debug section. Role: checks common-symbol resolution and discarded/debug relocation handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data3a.s`
Purpose: common `foo` plus entry symbols in text. Integration: linked with `3b` to test common vs weak function conflict.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data3b.s`
Purpose: weak function definition named `foo`. Role: conflict counterpart to common object `foo`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data4.s`
Purpose: common `v_i` whose address is stored in writable `.data`. Role: tests common resolution in ordinary data relocations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm-data5.s`
Purpose: same common `v_i`, but address stored in `.rodata`. Study note: checks readonly-section relocation differences.

## `sources/binutils-gdb/ld/testsuite/ld-elf/comm1.c`
Purpose: runtime test that tentative definition `foo` is zero-initialized and shared across TUs. Role: executable side for common-symbol semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/compress1-alt.s`
Purpose: alternate tiny compressed-debug-section payload. Role: paired with compression tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/compress1.s`
Purpose: full handcrafted DWARF unit used to test debug-section compression and preservation. Study note: this is a reference-quality synthetic DWARF producer with `.debug_info`, `.debug_line`, `.debug_abbrev`, `.debug_pubnames`, and `.debug_aranges`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/data1.c`
Purpose: defines several aligned arrays with varying alignments from `data1.h`. Role: provider for dynbss/alignment runtime checks.

## `sources/binutils-gdb/ld/testsuite/ld-elf/data1.h`
Purpose: shared alignment constants and externs. Integration: ABI contract for `data1.c` and tests using it.

## `sources/binutils-gdb/ld/testsuite/ld-elf/data2.c`
Purpose: weak alias `foo_alias` to `foo` and mutator `bar()`. Role: used in weak-alias resolution/runtime relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/del.cc`
Purpose: custom global delete/delete[] operators. Integration: companion to `new.cc`/`dl5*` tests for C++ operator resolution across links.

## `sources/binutils-gdb/ld/testsuite/ld-elf/discard1.s`
Purpose: live data `bar`, discardable section symbol `there`, and debug references to both. Role: tests relocation treatment into explicitly discarded sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/discard2.s`
Purpose: same idea with both `here` and `there` global. Role: variant on symbol visibility in discarded-section handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl1.c`
Purpose: DSO function `foo` reading external `bar`. Role: runtime symbol interposition test with `dlopen`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl1main.c`
Purpose: `dlopen`/`dlsym` driver for `dl1.c`. Study note: checks RTLD_GLOBAL exposure of main’s `bar` to the DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl2.c`
Purpose: DSO `bar` using global `foo` and calling `xxx`. Role: tests whether main’s `xxx` and `foo` interpose correctly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl2main.c`
Purpose: main executable defining `xxx`, setting `foo`, and calling DSO `bar`. Integration: runtime interposition counterpart to `dl2.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl2xxx.c`
Purpose: alternate DSO-side `xxx`. Role: lets tests distinguish whether main or DSO definition wins.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl3.cc`
Purpose: DSO function throwing C++ exception type `A`. Role: tests exception type identity across shared-library boundary.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl3header.h`
Purpose: shared exception type definition `A`. Integration: same definition must be seen by both thrower and catcher.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl3main.cc`
Purpose: main catches `A` thrown from DSO. Role: runtime validation of C++ EH across DSOs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl4.c`
Purpose: DSO using two globals and two callbacks `xxx1/xxx2`. Role: broader symbol interposition/runtime binding test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl4main.c`
Purpose: main-side provider of `xxx1/xxx2` and globals. Integration: runtime driver for `dl4.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl4xxx.c`
Purpose: DSO-local definitions of `xxx1/xxx2`. Role: lets tests observe symbol-preference rules against main definitions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl5.cc`
Purpose: runtime test for global `new[]`/`delete[]` overloading. Role: checks linker resolves custom operators from `new.cc`/`del.cc` and counts calls.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl5.h`
Purpose: simple class `A` used in operator new/delete tests. Integration: keeps allocation target type stable.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl6.c`
Purpose: DSO function `foo` printing whether `bar` resolves to DSO or main. Role: runtime symbol interposition/visibility test across multiple link modes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl6amain.c`
Purpose: `dlopen` driver for `libdl6a.so`. Role: variant A of runtime resolution test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl6bmain.c`
Purpose: `dlopen` driver for `libdl6b.so`. Integration: variant B.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl6cmain.c`
Purpose: `dlopen` driver for `libdl6c.so`. Integration: variant C.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dl6dmain.c`
Purpose: `dlopen` driver for `libdl6d.so`. Integration: variant D.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dt-relr-1.s`
Purpose: RELR negative case where referenced offset is not multiple of 2. Role: linker should avoid `DT_RELR`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dt-relr-2.s`
Purpose: richer RELR candidate set with one disqualifying odd offset. Study note: tests that one bad relocation blocks RELR usage.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dt-relr-3.s`
Purpose: RELR negative case due to section alignment not multiple of 2. Role: tests structural preconditions for RELR packing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dt-relr-glibc-1.c`
Purpose: emits many pointer relocations to local statics. Role: positive RELR-packing candidate set resembling glibc workloads.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dummy.c`
Purpose: empty C file. Role: placeholder TU for tests needing an object with no symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dummy.s`
Purpose: empty assembly placeholder. Role: same as `dummy.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf1.c`
Purpose: defines `foo` and `doprintf()`. Integration: used with `dwarf1main.c` to test duplicate/common DWARF type handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf1.h`
Purpose: shared struct declaration and `doprintf` prototype. Role: keeps DWARF type identities aligned across TUs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf1main.c`
Purpose: main defining its own `foo` and calling `doprintf`. Role: tests linker/debug handling of duplicated type/variable names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf2a.c`
Purpose: TU with globals and function for DWARF duplicate-symbol tests. Role: paired with `dwarf2b.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf2b.c`
Purpose: conflicting values for same globals and a `main`. Role: debug/link conflict test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dwarf3.c`
Purpose: no-DWARF regression case calling external `bar`. Role: ensures dwarf parser doesn’t crash when there is no debug info.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dynamic-1.c`
Purpose: defines function named `dynamic` and a trivial `main`. Role: smoke test around symbol named like linker concept `dynamic`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dynamic1.s`
Purpose: empty `.data1` section aligned to 16. Role: linker-script section mapping helper.

## `sources/binutils-gdb/ld/testsuite/ld-elf/dynbss1.c`
Purpose: runtime alignment assertions for `a1..a4`. Integration: checks dynamic BSS/common placement preserves requested alignment.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh-frame-hdr.s`
Purpose: single CFI-described `_start`. Role: produces `.eh_frame` so linker can generate/test `.eh_frame_hdr`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh-group1.s`
Purpose: CFI in COMDAT group `sectgroup`. Role: tests grouped `.eh_frame` retention/discard.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh-group2.s`
Purpose: grouped CFI with LSDA in `.gcc_except_table`. Integration: ensures if FDE is discarded, LSDA handling stays correct.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh1.s`
Purpose: handcrafted `.eh_frame` with one CIE/FDE. Role: baseline for EH-frame merge/relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh1a.s`
Purpose: tiny `.eh_frame` filler with zero word. Role: extra contributor to EH merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh2a.s`
Purpose: 4-byte aligned `.eh_frame` filler. Role: alignment variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh3.s`
Purpose: like `eh1.s` but 16-byte aligned frame section. Role: alignment-sensitive EH merge test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh3a.s`
Purpose: 8-byte zero filler in `.eh_frame`. Integration: companion to `eh3.s`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh4.s`
Purpose: two x86-64 functions with full hand-written FDEs/CIEs using pcrel augmentation. Study note: strong regression file for EH-frame dedup and pcrel relocation correctness.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh4a.s`
Purpose: `.eh_frame` zero filler for `eh4` merge tests. Role: extra input shaping layout.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh5.s`
Purpose: several synthetic CFI procedures mixing personality and LSDA settings. Role: tests CIE sharing/splitting based on personality augmentation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh5a.s`
Purpose: same as `eh5.s` but with different personality symbol. Role: confirms personality identity affects merge.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh5b.s`
Purpose: like `eh5.s`, but main/start symbols live in same file and no personality definition. Role: tests unresolved/personality reference handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/eh6.s`
Purpose: CFI personality encoded indirectly via pointer in `.data.rel.ro`. Role: validates indirect personality-pointer relocations in EH data.

## `sources/binutils-gdb/ld/testsuite/ld-elf/ehdr_start-strongref.s`
Purpose: strong reference to `__ehdr_start` from `.rodata`. Role: tests linker synthesis of `__ehdr_start` when strongly referenced.

## `sources/binutils-gdb/ld/testsuite/ld-elf/ehdr_start.s`
Purpose: weak reference to `__ehdr_start`. Integration: contrast with strong-reference behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/empty.s`
Purpose: essentially empty executable skeleton defining standard entry aliases. Role: smoke input for many linker-script/symbol tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/empty2.s`
Purpose: same as `empty.s` but references absolute `constant`. Role: tests preservation of `.equiv` symbols in otherwise empty links.

## `sources/binutils-gdb/ld/testsuite/ld-elf/end.c`
Purpose: visible function `foo` printing `TEST1`. Role: provider for end-symbol/visibility tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/endhidden.c`
Purpose: hidden `foo`. Integration: visibility variant of `end.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/endprotected.c`
Purpose: protected `foo`. Integration: another visibility variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/endsym.s`
Purpose: common symbols `end` and `end2`. Role: tests collision/special handling with linker-generated `_end`-style names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/exclude1.s`
Purpose: data symbol referring to `exclude_sym`. Role: used with `--exclude-libs` style tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/exclude2.s`
Purpose: defines `exclude_sym` and common `exclude_common`. Integration: provider for exclusion tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/exclude3.s`
Purpose: executable skeleton plus `.foo1` section marked with exclude flag `"e"`. Role: tests section exclusion semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/export-class-def.s`
Purpose: defines protected/hidden/internal symbols in data with explicit export classes. Role: baseline for symbol visibility-class propagation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/export-class-dep.s`
Purpose: data references to symbols from `export-class-def.s`, then more visibility-class definitions. Role: tests dependent relocations to non-default visibilities.

## `sources/binutils-gdb/ld/testsuite/ld-elf/export-class-lib.s`
Purpose: library-style definitions of `protected_foo`, `hidden_foo`, `internal_foo`. Integration: provider for export-class tests across DSOs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/export-class-ref.s`
Purpose: plain data references to `protected_baz`, `hidden_baz`, `internal_baz`. Role: relocation consumer for visibility tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/expr1.s`
Purpose: creates one alloc-exec and one alloc-write custom section. Role: linker-script expression/section-start tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/fini.c`
Purpose: C `.fini_array` producer with three functions. Role: runtime ordering test for fini arrays.

## `sources/binutils-gdb/ld/testsuite/ld-elf/fini0.s`
Purpose: executable skeleton plus `.fini` section start symbol `foo`. Role: layout/alignment tests for legacy `.fini`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/fini1.s`
Purpose: small aligned `.fini` fragment `foo1`. Integration: fragment contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/fini2.s`
Purpose: more strictly aligned `.fini` fragment `foo2`. Role: alignment variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/fini3.s`
Purpose: `.fini` fragment with intermediate alignment. Role: completes alignment matrix.

## `sources/binutils-gdb/ld/testsuite/ld-elf/finin.s`
Purpose: final `.fini` fragment with high alignment. Study note: used to see final output-section alignment choice.

## `sources/binutils-gdb/ld/testsuite/ld-elf/flags1.s`
Purpose: tiny object for ELF flag propagation tests. Role: baseline symbol-bearing contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo.c`
Purpose: visible `foo` plus `.init_array` registration. Role: paired with `begin.c`/`main.c` for init-order tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo.map`
Purpose: version script exporting only `foo`. Role: controls symbol visibility/version in tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo0.s`
Purpose: executable skeleton plus start of custom `.foo` function section. Role: layout/alignment test analogous to `.init/.fini` cases.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo1.s`
Purpose: small `.foo` fragment. Integration: contributor fragment.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo2.s`
Purpose: highly aligned `.foo` fragment. Role: alignment-pressure contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foo3.s`
Purpose: medium aligned `.foo` fragment. Role: alignment matrix.

## `sources/binutils-gdb/ld/testsuite/ld-elf/foon.s`
Purpose: final highly aligned `.foo` fragment `last`. Role: determines end alignment/layout of output `.foo`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/frame.s`
Purpose: minimal `.eh_frame` section with 0 word. Role: smoke input for frame-section handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/func1.c`
Purpose: two empty functions `foo` and `bar`. Role: simple provider for function symbol tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/gap.s`
Purpose: tiny text payload. Role: linker-script gap/fill tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/gnubegin.rS`
Purpose: expected `readelf -S` regex ensuring compressed debug sections are named `.zdebug_*`. Role: golden-output sidecar.

## `sources/binutils-gdb/ld/testsuite/ld-elf/gnunormal.rS`
Purpose: same expected regex for normal case. Integration: output oracle.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group10.s`
Purpose: COMDAT group with text, mergeable rodata, data, and discard/keep sections. Role: tests how whole-group retention/discard interacts with unusual section flags and mergeable members.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group1a.s`
Purpose: COMDAT text group with weak `foo`. Role: duplicate-group resolution baseline.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group1b.s`
Purpose: COMDAT text group with global `foo` and extra `bar`. Integration: variant on group signature/member exposure.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group3a.s`
Purpose: COMDAT data group defining global object `foo`. Role: data-group duplicate resolution.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group3b.s`
Purpose: hidden-global variant of grouped object `foo`. Study note: visibility may affect which duplicate is kept.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group8.s`
Purpose: two separate COMDAT function groups `foo` and `bar`. Role: tests multiple independent COMDAT groups in one file.

## `sources/binutils-gdb/ld/testsuite/ld-elf/group9.s`
Purpose: COMDAT function `foo`, grouped data `foo.data`, and grouped function `bar` referencing that data. Role: checks relocations into grouped data from another COMDAT.

## `sources/binutils-gdb/ld/testsuite/ld-elf/header.s`
Purpose: fixed-size text followed by data word. Role: used in header-size/layout tests where exact section sizes matter.

## `sources/binutils-gdb/ld/testsuite/ld-elf/implib.s`
Purpose: exported vs non-exported data symbols for import-library generation tests. Role: linker should include only global/public definitions, not locals in `.bss`/`.data`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect-extern-access-1a.c`
Purpose: defines global `indirect_extern_access`. Role: provider for external-data access test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect-extern-access-1b.c`
Purpose: main reads external `indirect_extern_access` and prints `PASS`. Role: tests that indirect extern access works under property-note link settings.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect-extern-access-2a.c`
Purpose: defines function and returns its address. Role: function-address indirect extern access counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect-extern-access-2b.c`
Purpose: compares `&indirect_extern_access` against returned pointer. Role: runtime validation of function-address identity.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect-extern-access.S`
Purpose: `.note.gnu.property` producer setting GNU property type `0xb0008000`. Role: environment/input decoration for indirect extern access tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect1a.c`
Purpose: entry function calling `bar`. Integration: part of symbol-version indirection tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect1b.c`
Purpose: defines `foo` and versions it as `foo@FOO`. Role: provides versioned callee for indirect binding.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect1c.c`
Purpose: `bar` calling external `foo`. Role: intermediary layer for versioned call path.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect2.c`
Purpose: defines reference to `foo@@@FOO` and calls it from `bar`. Study note: unusual triple-`@` syntax tests indirect/default version mapping.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect3a.c`
Purpose: main calls `foo` and `bar`. Role: driver for versioned symbol interposition between main and DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect3b.c`
Purpose: main-side versioned `foo@FOO` printing `MAIN`. Integration: competing definition against DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect3c.c`
Purpose: DSO-side `foo` printing `DSO` and `bar` calling it. Role: runtime winner-selection test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect4a.c`
Purpose: same driver pattern as `3a` for multi-version `foo`. Role: runtime consumer.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect4b.c`
Purpose: two implementations versioned as `foo@@FOO2` and `foo@FOO1`. Study note: tests default-version choice and legacy-version reachability.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect4c.c`
Purpose: DSO-side plain `foo` plus `bar`. Integration: competitor against multi-version main symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect5.map`
Purpose: version script exporting `foo` and `bar`. Role: constrains visible API in indirect binding tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect5a.c`
Purpose: main passes address of global `bar` to external `foo(long*)`. Role: function/data name overlap and versioned resolution test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect5b.c`
Purpose: defines function `bar` and function `foo(long*)` printing both. Role: provider side for indirect binding test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/indirect6a.c`
Purpose: same caller pattern but global `bar` initialized to 1. Role: variant on indirect binding with initialized data.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init-fini-arrays.s`
Purpose: references weak `__init_array_start`/`__fini_array_start` style symbols from actual array sections. Role: checks linker synthesizes both double-underscore and triple-underscore start symbols as expected.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init-mixed.c`
Purpose: runtime order test mixing `.init_array.*`, `.fini_array.*`, legacy `.ctors.*`, and `.dtors.*`. Study note: this is the key reference for constructor/destructor priority ordering across old and new mechanisms.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init.c`
Purpose: simple `.init_array` producer. Role: baseline init-array ordering test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init0.s`
Purpose: executable skeleton plus start of legacy `.init` section. Role: layout/alignment tests for `.init`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init1.s`
Purpose: small `.init` fragment `foo1`. Integration: contributor fragment.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init2.s`
Purpose: highly aligned `.init` fragment `foo2`. Role: alignment case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/init3.s`
Purpose: medium aligned `.init` fragment `foo3`. Role: alignment matrix.

## `sources/binutils-gdb/ld/testsuite/ld-elf/initn.s`
Purpose: final highly aligned `.init` fragment `last`. Role: affects final output-section alignment.

## `sources/binutils-gdb/ld/testsuite/ld-elf/interleave.s`
Purpose: two data subsections with patterned bytes. Role: tests linker interleaving/ordering by subsection name.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linkinfo1.s`
Purpose: single `call foo@PLT`. Role: minimal input for link-info / PLT diagnostic tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linkonce1a.s`
Purpose: `.gnu.linkonce.d.dummy` data contributor. Role: tests linkonce section coalescing.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linkonce1b.s`
Purpose: executable skeleton plus second linkonce data contribution and debug-frame reference to `foo`. Role: checks relocations into discarded/kept linkonce sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linkoncerdiff1.s`
Purpose: two empty `.gnu.linkonce.t.*` sections with globals. Role: setup for relocation-difference tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linkoncerdiff2.s`
Purpose: linkonce text sections plus `.gnu.linkonce.r.foo` referencing both. Study note: comment documents a currently suppressed incorrect linker behavior, making this file a known-bug regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/linux-x86.S`
Purpose: tiny Linux x86/x86-64 startup + generic `syscall` wrapper + GNU property note. Role: standalone harness for tests needing a freestanding executable with predictable entry and syscalls.

## `sources/binutils-gdb/ld/testsuite/ld-elf/lma.s`
Purpose: 4-byte text payload. Role: used by scripts testing load memory address behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/loadaddr.s`
Purpose: creates text, custom text/data, and `.data` sections each with fixed-size payloads. Role: linker-script `LOADADDR`/address-expression testbed.

## `sources/binutils-gdb/ld/testsuite/ld-elf/local1.map`
Purpose: version script marking `foo` local even if otherwise global/protected. Role: visibility override test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/local1.s`
Purpose: protected global object `foo`. Integration: paired with `local1.map` to see if map file can localize protected symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/main.c`
Purpose: trivial `main` printing `MAIN`. Role: generic executable driver for many shared-library tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/maxpage1.s`
Purpose: tiny text/data executable skeleton. Role: max-page-size layout tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/maxpage5.s`
Purpose: entry in text, writable/executable `.foo`, and note section. Role: tests max-page-size segment splitting with mixed permissions and notes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/mbind1.s`
Purpose: comprehensive section-flag/SHF_GNU_MBIND matrix across data/text/bss/comdat and `.pushsection`. Study note: key reference for how memory-binding metadata is attached to sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/mbind2a.s`
Purpose: places one symbol in `.mbind.bss` with `sh_info=0` and one in `.mbind.data` with `sh_info=3`. Role: provider for runtime alignment checks in `mbind2b.c`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/mbind2b.c`
Purpose: runtime asserts both mbind-tagged symbols end up 0x4000-aligned. Role: executable validation for `mbind2a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge.s`
Purpose: mergeable string-section test with data references to string starts and differences. Role: validates merged-string relocation adjustment and symbol arithmetic.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge2.s`
Purpose: richer merge test covering string sections, mergeable fixed-size records, and non-string merge sections. Study note: good cross-section reference for how linker dedups overlapping data blocks, not just strings.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge3.s`
Purpose: mergeable string section with 8-byte alignment. Role: tests whether alignment is preserved under merged-string dedup.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge4a.c`
Purpose: runtime printer for strings/addresses supplied by `merge4b.s`. Role: validates that pointers into padding/merged strings still reference correct C strings after dedup.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge4b.s`
Purpose: hand-crafted mergeable strings with interior-label pointer `1b` pointing at a padding NUL. Study note: tests a subtle case where merged string coverage must not swallow extra terminators.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge5.a.s`
Purpose: defines global `.merge1` in mergeable string section with `"abc"`. Role: dedup across globals case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/merge5.b.s`
Purpose: second global `.merge2` with identical `"abc"`. Role: companion dedup case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/multibss1.s`
Purpose: macro-generated 80 large BSS sections. Role: stress test for section count, BSS placement, and memory-region handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed1a.c`
Purpose: defines `foo()` calling external `bar()`. Role: shared-library dependency test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed1b.c`
Purpose: defines `bar()` printing `OK`. Integration: provider of required dependency.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed1c.c`
Purpose: main calling both `foo()` and `bar()`. Role: verifies `DT_NEEDED` pruning/retention logic.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed2a.c`
Purpose: `dumpme()` calls `pam_end()`. Role: dependency-pruning test where symbol may be satisfied elsewhere.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed2b.c`
Purpose: defines `pam_end()`. Integration: companion provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed2c.c`
Purpose: main calling `dumpme()`. Role: driver for needed-library retention.

## `sources/binutils-gdb/ld/testsuite/ld-elf/needed3.c`
Purpose: main calling external `foo()`. Role: minimal executable depending on a DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/new.cc`
Purpose: custom global new/new[] implementations plus no-op `foo(A*)`. Integration: paired with `del.cc` and `dl5.cc` to test C++ operator resolution across link boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-elf/nobits-1.s`
Purpose: creates executable `.foo` and bogus executable `%nobits` `.bar`. Role: tests linker handling/normalization of nonsensical section type/flags combinations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/noinit-sections.s`
Purpose: defines `.noinit` and linkonce noinit sections. Role: tests special no-init section classification.

## `sources/binutils-gdb/ld/testsuite/ld-elf/noload-1.s`
Purpose: one writable `TEST` section with byte. Role: used with scripts marking sections `NOLOAD`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/noload-3.s`
Purpose: `.foo2`, `.foo1`, `.foo` sections with different flags/contents. Role: richer `NOLOAD`/section-type script testbed.

## `sources/binutils-gdb/ld/testsuite/ld-elf/non-contiguous.s`
Purpose: multiple readonly data sections sized to fit different RAM regions. Role: linker-script non-contiguous memory placement test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note-1.s`
Purpose: executable section `.foo` plus `.note`. Role: note-placement/segment-splitting test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note-2.s`
Purpose: text, awx `.foo`, and note. Role: variant on segment layout with code both before and after a writable/executable section.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note-3.s`
Purpose: text symbol `foo` plus note. Role: note placement relative to live code symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note1_1.s`
Purpose: hidden linkonce thunk plus function `foo` storing its address. Role: tests note/debug/symbol handling with hidden linkonce thunks.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note1_2.s`
Purpose: sibling thunk/function `bar` with same hidden linkonce thunk section name. Integration: duplicate/coalescing counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/note3.s`
Purpose: only `.note.GNU-stack`. Role: marker-only input used in stack-note behavior tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-10.s`
Purpose: `.text`, `.data.1`, and `.rodata` inputs. Role: orphan-section placement test with both data and rodata.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-11.s`
Purpose: grouped orphan sections plus ordinary `.text/.data`. Role: tests orphan placement when some inputs are COMDAT/group members.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-12.s`
Purpose: `.debug_info` plus ordinary text/data. Role: checks non-alloc orphan placement relative to alloc sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-13a.s`
Purpose: executable skeleton plus alloc `.foo`. Integration: one contributor in multi-object orphan-order tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-13b.s`
Purpose: second `.foo` contributor. Role: multi-input ordering.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-13c.s`
Purpose: third `.foo` contributor. Role: extends orphan ordering/repeat-section case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-7.map`
Purpose: expected map excerpt showing `.notbad` and `.note.bar` discarded. Role: oracle for orphan/discard behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-8.map`
Purpose: expected map excerpt showing `.notbad` and `.note.bar` retained and placed. Integration: positive oracle.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-9.s`
Purpose: `.text`, `.data`, `.data.1`, and `.rodata` inputs. Role: another orphan-placement baseline.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan-region.s`
Purpose: text plus alloc/non-alloc orphan sections `.rodata`, `.moredata`, `.notdata`. Role: tests assignment of orphans to memory regions by attributes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan.s`
Purpose: text/data plus note and `.notbad` orphans. Role: master orphan/discard testcase.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan2.s`
Purpose: text plus `.modinfo` orphan. Role: special Linux-style alloc section placement test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3a.s`
Purpose: executable skeleton plus `.foo` nobits orphan. Role: one side of type/flag conflict tests for same orphan name.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3b.s`
Purpose: `.foo` progbits alloc contributor. Integration: conflicting-type counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3c.s`
Purpose: `.foo` progbits no-alloc contributor. Role: flag-conflict contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3d.s`
Purpose: another nobits alloc `.foo`. Role: repeat contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3e.s`
Purpose: another progbits alloc `.foo`. Role: repeat contributor.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan3f.s`
Purpose: another progbits no-alloc `.foo`. Role: completes conflict matrix.

## `sources/binutils-gdb/ld/testsuite/ld-elf/orphan4.s`
Purpose: executable orphan `.foo` before `.text`. Role: tests orphan sorting relative to standard text.

## `sources/binutils-gdb/ld/testsuite/ld-elf/overlay.s`
Purpose: multiple code sections of known sizes for overlay/linker-script tests. Role: layout only; no symbol logic.

## `sources/binutils-gdb/ld/testsuite/ld-elf/p_align-1.c`
Purpose: runtime alignment test for a symbol with very large requested alignment. Role: validates program-header `p_align` and loader-visible alignment.

## `sources/binutils-gdb/ld/testsuite/ld-elf/persistent-sections.s`
Purpose: defines `.persistent` and linkonce persistent sections. Role: tests recognition of persistent storage sections distinct from `.noinit`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11138-1.c`
Purpose: DSO `foo()` calling `bar()` where both are versioned/exported. Role: runtime test for symbol interposition under versioning.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11138-1.map`
Purpose: version script exporting `bar` and `foo` in `VERS_1`. Role: controls DSO ABI.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11138-2.c`
Purpose: main defines its own `bar()` and calls DSO `foo()`. Role: checks whether DSO-internal call to `bar` is preempted by main.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11138-2.map`
Purpose: version script exporting only `main`. Role: keeps executable symbol surface narrow.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11304a.s`
Purpose: `.zzz` executable orphan plus `.text`. Role: orphan ordering regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr11304b.s`
Purpose: same as `a`. Integration: second input to multi-object orphan case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr12851.s`
Purpose: malformed/odd `.note.stapsdt` referencing `.stapsdt.base`. Role: regression around stap note/base-symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr12975.s`
Purpose: two simple text sections `foo` and `bar`. Role: baseline for section-gc/order regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13177.s`
Purpose: text symbol `foo` plus data object holding address of `bar` from another section. Role: opt-out/data-relocation regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13195.c`
Purpose: trivial `main`. Role: driver for versioned symbol testcase.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13195.s`
Purpose: defines `new_foo` versioned as `foo@@VERS_2.0` in custom text section. Role: provider for version-default selection test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13250-1.c`
Purpose: writes `-1` across tentative array `common1[8]`. Role: common-size/runtime semantics test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13250-2.c`
Purpose: reads back `common1[4]` after calling `foo()`. Integration: caller side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13250-3.c`
Purpose: main defines smaller `common1[1]` and `common2[2]`, then validates runtime layout/zeroing. Study note: tests common symbol sizing/merging across TUs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr13839.s`
Purpose: minimal executable skeleton. Role: generic regression harness input.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14170a.s`
Purpose: executable skeleton with data references to `foo` and `bar`. Role: provider side for symbol-size/type edge case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14170b.s`
Purpose: data objects `foo` and `bar`. Integration: definitions for `pr14170a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14170c.s`
Purpose: hidden common `foo`. Role: visibility/common resolution edge case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14323-1.c`
Purpose: runtime weak-alias test reading `foo_alias` and calling `bar()`. Role: validates alias visibility with section-start symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14323-2.c`
Purpose: defines `foo` in custom section `_data_foo`, weak alias `foo_alias`, and returns `__start__data_foo`. Study note: this combines aliasing with linker-generated section-start symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14525.c`
Purpose: compares `&main` with `__executable_start`. Role: sanity test for linker-defined executable-start symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14862-1.c`
Purpose: weak function call guarded by `if (bar)`. Role: runtime weak-call/version-script regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14862-2.c`
Purpose: defines `bar()` printing `OK`. Integration: provider side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14862.map`
Purpose: version script exporting `bar` in `VERS_1`. Role: controls DSO symbol version.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr14926.s`
Purpose: minimal executable skeleton. Role: regression harness.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16322.s`
Purpose: data.rel.ro pointer `px1` to `fx1`. Role: relocation/readonly-relocation alignment test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16452.map`
Purpose: version script exporting `f`. Role: used with weak/default function test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16452a.c`
Purpose: defines `f()`. Integration: DSO/provider side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16452b.c`
Purpose: weak-declares `f()` and calls it if present. Role: runtime weak/version-script interaction test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16496a.c`
Purpose: defines `sd_get_seats()`. Role: provider for symbol-version/call-through test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16496a.map`
Purpose: version script exporting `sd_get_seats` in `LIBSYSTEMD_209`. Role: mimics real-world symbol versioning.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16496b.c`
Purpose: `call_sd_get_seats()` calling versioned symbol. Integration: consumer side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr16498a.s`
Purpose: defines large aligned data and TLS objects `foo`/`bar`. Role: tests segment and TLS alignment interactions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068.s`
Purpose: data pointer chain start `a -> b -> c -> d -> e`. Role: tests recursive symbol-value resolution across many objects.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068a.s`
Purpose: second link in pointer chain `a` points to `b`. Integration: one step in chain.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068b.s`
Purpose: third link `b` points to `c`. Role: chain continuation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068c.s`
Purpose: fourth link `c` points to `d`. Role: chain continuation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068d.s`
Purpose: fifth link `d` points to typed object `e`. Role: typed object in chain.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068e.s`
Purpose: terminal symbol `e` without storage. Role: tests zero-sized/end-of-chain symbol resolution.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17068ez.s`
Purpose: terminal symbol `e` pointing to undefined `z`. Role: unresolved-chain variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17550-1.s`
Purpose: grouped data section referencing alias `x_alias` set to `x`. Role: tests aliases inside COMDAT groups and relocation retention.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17550-2.s`
Purpose: grouped data section defining only `x`. Integration: duplicate-group counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17550-3.s`
Purpose: external `.data` reference to grouped `y`, plus group containing `y`, `x`, and alias `x_alias`. Role: tests group retention when referenced from outside.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17550-4.s`
Purpose: like `-3` but `y` is global. Study note: global visibility may affect group signature/retention.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr17615.s`
Purpose: common symbol `foo`. Role: tiny regression input for common-symbol behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18458a.c`
Purpose: defines `a()` printing `PASS`. Integration: provider in call-chain test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18458b.c`
Purpose: `b()` calling `a()`. Role: intermediary function.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18458c.c`
Purpose: main plus function-pointer comparison against `a`. Role: tests function-address equality through linker/PLT setup.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18718.c`
Purpose: defines `new_foo` as default version `foo@@VERS_2.0`, checks pointer equality with external `foo`. Study note: validates default-version aliasing still yields identical function addresses.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18720a.c`
Purpose: main calling `foo`, `bar`, and checking `foo` vs `foo_alias`. Role: runtime alias equality test under versioning.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18720b.c`
Purpose: main-side `foo@FOO` plus assembler alias `foo_alias`. Role: provider for alias/version tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18720c.c`
Purpose: DSO-side plain `foo` and `bar`. Integration: competing definition for interposition test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr18735.s`
Purpose: data objects `foo@FOO` and `bar@@FOO`. Role: tests versioning of object symbols, not just functions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19005.s`
Purpose: two text sections with different alignments and symbols `_start`/`aligned`. Role: section-order/alignment regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19073.map`
Purpose: version script exporting `foo` in `VERS.1`. Role: symbol-version control.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19073.s`
Purpose: weak alias `foo` to `__foo` plus versioning `foo@@VERS.1`. Study note: tests versioning through alias/set constructs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19162a.s`
Purpose: alloc-only `.AAA` section. Role: compared with writable variant to test section-flag conflict/merge.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19162b.s`
Purpose: writable `.AAA` section. Role: flag-conflict counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19539.s`
Purpose: `.prefix` section with address of `foo`. Role: linker-script prefix/special-section symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19553.map`
Purpose: version script exporting `foo`. Role: controls weak/strong versioned replacement tests.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19553a.c`
Purpose: main calling `foo`. Role: runtime consumer for versioned weak/strong providers.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19553b.c`
Purpose: weak `foo()` printing `pr19553b`. Integration: weak provider variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19553c.c`
Purpose: versioned strong `foo@FOO` printing `pr19553c`. Role: versioned provider variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19553d.c`
Purpose: another weak `foo()` printing `pr19553d`. Role: alternative provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19579a.c`
Purpose: runtime test that `foo`/`bar` arrays and returned pointers match expected storage/initialization. Role: array/common/data access validation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19579b.c`
Purpose: defines arrays and returns their addresses. Integration: provider side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19617.s`
Purpose: data object `bar` plus standard entry aliases. Role: symbol-table/entry-point regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19698.s`
Purpose: simple function `foo`. Role: provider for assorted regressions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19719a.c`
Purpose: main compares return values of `foo()` and `bar()` under weak external `fun`. Role: runtime weak-function consistency test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19719b.c`
Purpose: `foo()` conditionally calls weak `fun`. Integration: first caller.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19719c.c`
Purpose: `bar()` conditionally calls weak `fun`. Integration: second caller.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19719d.c`
Purpose: defines `fun()` returning 20. Role: provider enabling both weak checks.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr19789.s`
Purpose: versioned aliases `foo@@VERS.2` and `foo@VERS.1` via `__foo`/`__foo1`. Role: tests versioning through `.set`/assignment aliases.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20513a.s`
Purpose: standard entry aliases in `.text.startup`. Role: startup-section exclusion/ordering regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20513b.s`
Purpose: entry aliases in excluded executable section `.text.exclude` (`"axe"`). Role: tests exclusion flag on startup-like sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20528a.s`
Purpose: `main` in ordinary `.text.startup`. Role: control for excluded-section variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20528b.s`
Purpose: `main1` in excluded `.text.startup` (`"axe"`). Role: tests section exclusion flag semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20828-v.s`
Purpose: versioned function `foo@@ver_foo` and data object `bar` pointing at `foo`. Role: tests whether versioned symbol address in data resolves correctly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20828.s`
Purpose: minimal data byte. Integration: likely filler/companion for `pr20828-v.s`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20995a.s`
Purpose: executable skeleton holding addresses of `rw` and `ro`. Role: tests relocation placement depending on output section writability.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20995b.s`
Purpose: defines writable `rw` in `.data` and oddly typed object `ro` in `.text`. Role: mixed text/data object-address regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr20995c.s`
Purpose: defines `rw` in `.data` and `ro` in `.data.rel.ro`. Integration: readonly-relocation variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21086.c`
Purpose: trivial PASS-printing main. Role: runtime driver for associated link regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21233-l.s`
Purpose: data object `bar`. Integration: provider for `pr21233.s` reference.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21233.s`
Purpose: empty function `foo` plus data pointer to `bar`. Role: checks relocations from data to external object when function is zero-sized.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21384.s`
Purpose: single data byte. Role: minimal regression input.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21389.map`
Purpose: version script exporting `foo` object. Role: object-symbol versioning visibility control.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21389.s`
Purpose: data object `foo`. Integration: provider for version-script test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21562a.s`
Purpose: data object `bar` initialized to `__start_scnfoo` (or underscored variant). Role: checks linker-generated `__start_<section>` symbols for custom section names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21562b.s`
Purpose: like `a`, but references `__stop_scnfoo`. Role: companion stop-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21703-1.s`
Purpose: function `foo` size 4. Integration: linked with larger variants to test symbol version selection with differing sizes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21703-2.s`
Purpose: function `foo` size 16. Role: size-variant provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21703-3.s`
Purpose: defines `foo@FOO` size 4 and `foo@@FOO1` size 32 via `foo1`. Role: versioned-size comparison case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21703-4.s`
Purpose: defines `bar` and `bar1` but versions both as `foo@FOO` / `foo@@FOO1`. Role: tests versioned symbol names decoupled from underlying symbol names/sizes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21884a.s`
Purpose: `_main` storing address of function `bar`. Role: address-of-function relocation regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21884b.s`
Purpose: defines function `bar`. Integration: provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21903.s`
Purpose: data pointer to common `foo` and text symbol `bar`. Role: common-symbol relocation regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21904.s`
Purpose: common `foo` only. Role: minimal common-symbol provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-1a.c`
Purpose: TU with `__verbose` section variable value 5 and checks `__start/__stop___verbose`. Role: positive start/stop symbol test across multiple TUs.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-1b.c`
Purpose: second TU with `__verbose` value 10. Integration: multi-contributor variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-1c.c`
Purpose: main TU with `__verbose` value 6 and calls `foo1/foo2`. Role: runtime validation that section aggregation and start/stop symbols include all contributors in order.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-2a.c`
Purpose: TU with `__verbose` value 5 but lenient check when start==stop. Role: executable-side half of DSO `__start` visibility test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-2b.c`
Purpose: DSO-side `__verbose` contributor value 10. Role: checks whether `__start___verbose` can be located inside a DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-2c.c`
Purpose: `dlopen`/`dlsym` driver loading `foo2` and `__start___verbose` from DSO. Study note: distinguishes executable-local vs DSO-exported start/stop behavior.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-3a.c`
Purpose: function `foo3()` checking `__start___verbose` without defining a contributor locally. Role: validates cross-TU access to section-boundary symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-3c.c`
Purpose: main with local `__verbose` contributor 6 and calls `foo1/foo2/foo3`. Integration: multi-TU aggregate runtime test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-4.c`
Purpose: uses `dlsym(RTLD_DEFAULT, "__start___verbose")` and local `__verbose` contributor. Role: checks default lookup should not expose executable-only synthesized start symbol even though direct reference works.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21964-5.c`
Purpose: similar to `-4`, but expects `dlsym` to find the symbol via another linked object/DSO while direct reference still works. Role: variant on visibility/export of synthesized start symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21978a.c`
Purpose: defines `foo()`. Role: provider for multiple-definition/dedup regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr21978b.c`
Purpose: defines `bar()`. Integration: second provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22150a.s`
Purpose: function `bar`. Role: provider for pointer/reference from custom section.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22150b.s`
Purpose: `_start` in `.text._start`, `foo` in `.text.bar` storing address of `bar`. Role: cross-text-section relocation regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22263-1a.c`
Purpose: `__thread int *foo` and `bar()` storing through it. Role: TLS pointer relocation/runtime test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22263-1b.c`
Purpose: `_start` sets TLS pointer `foo=&x`. Integration: executable side for TLS pointer test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22269-1.c`
Purpose: weak data symbol `foo` tested by address. Role: runtime weak-data reference test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22269.s`
Purpose: data.rel.ro.local containing weak function pointer `func`. Role: checks relocation treatment of weak local-ish readonly pointers.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22319.s`
Purpose: one data byte. Role: minimal regression input.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22374a.s`
Purpose: data pointer to `foo`. Role: provider for object-vs-function symbol reference regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22374b.s`
Purpose: defines function `foo`. Integration: callee/provider for address relocation.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22393-1.s`
Purpose: readonly object `fx1`, pointer `px1` in `.data.rel.ro`, and executable skeleton. Role: section/segment classification test for relocatable readonly data.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22393-2a.c`
Purpose: defines `test()` printing `PASS`. Role: provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22393-2b.c`
Purpose: main calling `test()`. Integration: runtime driver.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22450.s`
Purpose: deliberately misnamed GNU property note section `.note.gnu`. Role: linker should not treat it as `.note.gnu.property`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22471a.s`
Purpose: empty input. Role: paired with `pr22471b.s` to test synthesized `__bss_start` even when one object is empty.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22471b.s`
Purpose: entry aliases storing address of `__bss_start` (or underscored variant). Role: checks linker defines BSS-start symbols without explicit `.bss` contributors.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22649-1.s`
Purpose: data symbol `foo` pointing to `bar`. Role: provider for hidden/global alias visibility regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22649-2a.s`
Purpose: both `foo` and `bar` hidden/globals at same location, data pointing to `foo`. Role: hidden alias/reference case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22649-2b.s`
Purpose: only `foo` hidden, `bar` global aliasing same location. Integration: visibility asymmetry variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22677.s`
Purpose: defines preinit/init/fini array sections plus entry aliases. Role: layout and synthesized start/stop tests across all init-array families.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22836-1.s`
Purpose: COMDAT `.debug_macro` section. Role: tests grouped debug section retention.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr22836-2.s`
Purpose: non-COMDAT `.debug_macro` and `.comment` sections with group flags. Role: validates debug/comment grouping semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23161.map`
Purpose: version script exporting all symbols. Role: needed so linker-defined `_end/_edata/__bss_start` visibility can be tested explicitly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23161a.c`
Purpose: `foo()` uses `_end`, `_edata`, `__bss_start`. Role: tests references to linker-defined end symbols under exported visibility.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23161b.c`
Purpose: stores addresses of `_end/_edata/__bss_start` and calls `foo()`. Integration: executable-side use of these special symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23161c.c`
Purpose: hidden declarations of the same linker-defined symbols. Role: contrasts hidden vs default-visibility declarations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23162.map`
Purpose: version script exporting everything. Role: companion to `pr23162*` tests on linker-defined symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23162a.c`
Purpose: trivial `foo()`. Role: provider in end-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23162b.c`
Purpose: stores addresses of `_end/_edata/__bss_start` without calling `foo()`. Role: simpler special-symbol access case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23428.c`
Purpose: freestanding Linux auxv/program-header inspector using raw `syscall`. Study note: verifies presence of PT_LOAD entries at runtime and serves as a loader-layout smoke test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23591a.s`
Purpose: hidden reference to `__start___sancov_cntrs`. Role: tests synthesized section-start symbols for sanitizer coverage sections when hidden.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23591b.s`
Purpose: COMDAT text section `foo1`. Integration: provider for sanitizer-coverage grouping.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23591c.s`
Purpose: COMDAT `__sancov_cntrs` sections paired with COMDAT text `foo1/foo2`. Role: tests start-symbol synthesis and group retention for sanitizer coverage counters.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23648.s`
Purpose: entry object referencing `foo`, with additional `.text.test0/.text.test1` sections. Role: custom text-section ordering/address regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23658-1a.s`
Purpose: custom note section with 8-byte alignment and type 123456. Role: one contributor to note-merge/alignment regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23658-1b.s`
Purpose: note section with 4-byte alignment/type 12345. Role: alignment/type variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23658-1c.s`
Purpose: another 8-byte aligned note section. Role: merge ordering/alignment case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23658-1d.s`
Purpose: another 4-byte aligned note section. Role: completes note alignment matrix.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23658-3.s`
Purpose: data symbol `baz`. Integration: provider/helper for note regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23900-1.s`
Purpose: correct `.note.gnu.property` carrying GNU_PROPERTY_NO_COPY_ON_PROTECTED. Role: positive property-note parsing test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr23900-2.s`
Purpose: same property payload in incorrect section name `.note`. Role: negative control.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr2404a.c`
Purpose: function `bar()` calling `times()` and `time()`. Role: symbol-name collision/interposition runtime test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr2404b.c`
Purpose: main defines globals `times` and `time1`, then calls `bar()`. Study note: ensures libc function names do not collide with user data symbols unexpectedly.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr24526.s`
Purpose: note section referencing `.foo`, plus link-order-like `.bar/.zed` sections attached to `.foo`. Role: tests odd note/link-order interactions.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr24718-1.s`
Purpose: duplicate `.globl foo` declarations and size 1 function. Role: parser/symbol-table robustness regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr24819.s`
Purpose: both grouped and non-grouped `.data.foo` sections in one file. Role: tests section-name collision with COMDAT vs ordinary section.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25021.s`
Purpose: live/dead text sections with corresponding `.stack_sizes` link-order sections. Role: verifies GC removes stack-size metadata for dead code while keeping live metadata.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25022.s`
Purpose: alloc sections with link-order attachments to `.foo`/`.zed` plus unattached `.moo`. Role: tests ordering/placement of `SHF_LINK_ORDER` sections.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25207.s`
Purpose: executable skeleton plus `.rodata`. Role: simple alloc/non-alloc section ordering regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25458.map`
Purpose: version script exporting `__environ`, `_environ`, and `environ`. Role: controls visibility of multiple aliases.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25458a.s`
Purpose: `_start` stores address of `environ`. Role: consumer of aliased exported symbol.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25458b.s`
Purpose: defines `__environ` and weak aliases `_environ`/`environ`. Study note: object-symbol aliasing under version scripts.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-1.s`
Purpose: `__patchable_function_entries` section without link-order flag. Role: baseline patchable-function-entry handling.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-2.s`
Purpose: patchable-function-entry section with `SHF_LINK_ORDER` attached to `_start`. Role: proper form counterpart to `-1`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-3.s`
Purpose: two functions each with link-ordered patchable-function-entry sections. Role: multi-function ordering test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-4.s`
Purpose: same as `-3`, but with a note referencing `bar`. Role: tests GC/retention interaction with patchable entries.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-5.s`
Purpose: patchable-function-entry sections in plain `.text` rather than dedicated subsections. Role: looser-layout variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25490-6.s`
Purpose: COMDAT/grouped patchable-function-entry matrix with ordinary and unique groups. Study note: this is the broadest regression for patchable entry section semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25617-1a.c`
Purpose: main-side protected data symbol `protected` and pointer-equality test. Role: checks protected-data address identity across DSO/executable boundary.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25617-1b.c`
Purpose: consumer returning `&protected` and calling `test()`. Integration: provider side for protected-data address test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-1.c`
Purpose: runtime check that `_binary_pr25749_1_c_{start,end,size}` style symbols produce correct file size. Role: binary-blob special-symbol regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-1a.c`
Purpose: computes size via start/end subtraction. Role: primary implementation path for special binary symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-1b.c`
Purpose: computes size via `_binary_*_size` symbol address. Role: alternate implementation path.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-1c.c`
Purpose: hidden-declaration variant for `_binary_*_size`. Role: tests visibility on special generated symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-1d.c`
Purpose: combines start/end size computation with hidden `_begin` access. Role: extra check on linker-generated hidden special symbols.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-2.c`
Purpose: runtime check where size is exposed as data object rather than function. Integration: pairs with `2a/2b`.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-2a.s`
Purpose: data object `size` initialized to `_binary_*_size`. Role: visible-symbol variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25749-2b.s`
Purpose: same as `2a`, but `_binary_*_size` declared hidden. Role: visibility variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-1a.c`
Purpose: runtime check that address of absolute symbol `bar` equals 42. Role: tests absolute-symbol addresses in C.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-1b.s`
Purpose: absolute data symbol `bar = 42`. Role: provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-2a.c`
Purpose: runtime check for absolute symbol value `0xfffffff0U`. Role: negative/high-bit absolute address case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-2b.s`
Purpose: absolute symbol `bar = 0xfffffff0`. Integration: provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-3a.c`
Purpose: runtime check for negative-sign-extended absolute symbol `-0x80000001LL`. Role: sign-extension regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-3b.s`
Purpose: absolute symbol `bar = -0x80000001`. Role: provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-4a.c`
Purpose: runtime GOT-based absolute symbol address test on `0x7fffffff`. Role: C caller for target-specific assembly implementations.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-4b.s`
Purpose: 32-bit x86 PIC `get_bar()` returning `bar@GOT`. Role: ensures GOT entry for absolute symbol yields correct value/address semantics.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-4c.s`
Purpose: x86-64 GOTPCREL version of `get_bar()`. Role: 64-bit counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-5a.c`
Purpose: runtime GOT-based absolute symbol test for `0xfffffff0`. Role: high-bit case in PIC.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-5b.s`
Purpose: 32-bit x86 PIC `get_bar()` for high-bit absolute symbol. Role: sign/zero-extension regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-5c.s`
Purpose: x86-64 GOTPCREL counterpart for high-bit case. Role: 64-bit variant.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-6a.c`
Purpose: runtime GOT-based absolute symbol test for very large 64-bit negative-ish constant. Role: 64-bit absolute-address edge case.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr25754-6b.s`
Purpose: x86-64 GOTPCREL provider for huge absolute symbol `bar`. Role: tests large absolute values through GOT.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26094-1a.c`
Purpose: section `FOO` contributor and function returning linker-generated `__start_FOO`. Role: tests start-symbol generation for uppercase custom section names.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26094-1b.c`
Purpose: main calling `foo()`. Integration: runtime driver.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26094-1c.c`
Purpose: same section contributor but declares real variable `__start_FOO`. Role: negative/control case distinguishing linker-generated symbol from user-defined one.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26256-1.s`
Purpose: patchable-function-entry sections plus `.init.data`. Role: tests link-order/prefix interactions with special init data.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26256-2.s`
Purpose: unique `.text` sections and various `.linkorder` sections, some attached, some plain. Study note: this is a compact reference for `SHF_LINK_ORDER` sorting rules.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26256-3.s`
Purpose: alloc text/ro sections plus link-order-like readonly data tied to text sections. Role: tests ordering/placement of attached readonly metadata.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26302a.c`
Purpose: defines `foo()`. Role: provider in a simple cross-TU call regression.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26302b.c`
Purpose: defines `bar()` calling `foo()`. Integration: consumer side.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26391a.c`
Purpose: main obtains and calls three returned function pointers. Role: runtime test that returned addresses of TU-local statics remain callable/unique.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26391b.c`
Purpose: returns address of local static `bar()` printing `bar 1`. Role: provider 1.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26391c.c`
Purpose: returns address of local static `bar()` printing `bar 2`. Role: provider 2.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26391d.c`
Purpose: returns address of local static `bar()` printing `bar 3`. Role: provider 3.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26580-a.c`
Purpose: runtime test for weak `foo` load-state and alignment of three chars. Role: used with different commons/alignment providers to inspect section alignment changes.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26580-a.s`
Purpose: defines common `one` size 1. Role: low-alignment provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26580-b.c`
Purpose: defines 8-byte-aligned globals and real `foo()`. Role: high-alignment/loaded-library provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26580-b.s`
Purpose: defines common `one` size 8. Role: high-alignment common provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26590a.c`
Purpose: recursive factorial-like `f1()` and `select()=1`. Role: multi-DSO symbol-selection/interposition test.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26590b.c`
Purpose: recursive `f2()` and `select()=2`. Integration: competing provider.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26590c.c`
Purpose: main checks `select()==0` and `f2(0)==22222`. Study note: designed so a third provider can override `select()` while still using `f2()` from one DSO.

## `sources/binutils-gdb/ld/testsuite/ld-elf/pr26590d.c`
Purpose: override `select()=0`. Role: provider enabling final runtime expectation.
