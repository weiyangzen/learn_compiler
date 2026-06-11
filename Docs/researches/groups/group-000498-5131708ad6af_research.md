## `sources/binutils-gdb/ld/plugin.c`
GNU `ld`’s plugin runtime and LTO bridge. Key symbols/types are `plugin_t`, `plugin_input_file_t`, `plugin_load_plugins`, `plugin_object_p`, `get_symbols[_v2]`, and `plugin_notice`; it depends on BFD, linker callbacks, `plugin-api.h`, dynamic loading, and optional `mmap`. Integration role is claiming IR inputs, synthesizing dummy BFDs, exposing file/symbol callbacks to plugins, and translating linker state into plugin resolution classes. Main risks are mutable global state, tricky fd/`mmap` ownership, archive-member edge cases, and subtle ELF visibility/wrapping heuristics.

## `sources/binutils-gdb/ld/plugin.h`
Public `ld`-side declaration surface for plugin support. Exposes state flags (`report_plugin_symbols`, `no_more_claiming`) and lifecycle entry points such as `plugin_opt_plugin`, `plugin_load_plugins`, `plugin_maybe_claim`, and cleanup/read hooks. Depends on `lang_input_statement_type` from linker internals without pulling in full plugin API headers. Study note: this is the narrow interface other linker files use to avoid depending on `plugin.c` internals.

## `sources/binutils-gdb/ld/po/BLD-POTFILES.in`
Gettext extraction manifest for generated emulation source files (`e*.c`). No executable logic; its “symbols” are filenames used by the i18n build. Depends on the translation toolchain and generated linker emulation sources. Risk is maintenance drift: missing filenames silently drop translatable strings from catalogs.

## `sources/binutils-gdb/ld/po/SRC-POTFILES.in`
Gettext extraction manifest for hand-written `ld` sources, including `plugin.c`/`plugin.h`. It integrates with localization tooling rather than runtime behavior. Study note: this shows which source files are expected to contain user-facing diagnostics. Risk is stale coverage when new files with messages are added.

## `sources/binutils-gdb/ld/sysdep.h`
Host-portability umbrella header for the linker. Important configuration is inclusion of `config.h`, fallback macros for `REALPATH`, open/seek constants, `environ`, `stpcpy`, and `strtoull`, plus binary/text fopen selection. It depends on configure-time feature macros and standard C/POSIX headers. Integration role is normalizing host differences before the rest of `ld` includes anything; risk is ABI/host subtlety if a platform’s declarations mismatch these fallbacks.

## `sources/binutils-gdb/ld/testplug.c`
Configurable test plugin that exercises the transfer vector, hook registration, symbol addition, and optional symbol-resolution dumping. Key symbols are `onload`, `onclaim_file`, `onall_symbols_read`, `parse_option`, and the `claim_file_t`/`add_file_t` lists; it depends on `plugin-api.h` callbacks supplied by `plugin.c`. Integration role is testsuite stimulus for plugin option parsing and basic claim/add-symbol flows. Risks are intentional simplicity, manual heap management, and no cleanup of allocated symbol strings because it is test code.

## `sources/binutils-gdb/ld/testplug2.c`
Second test plugin focused on non-object IR files plus `get_input_file`, `get_view`, and `release_input_file`. It auto-claims `func.c`/`libfunc.a`, checks file size/view contents, verifies descriptor release, and can dump resolutions through `tv_get_symbols_v2`. Depends on plugin callbacks and `filenames.h` path-separator helpers. Study note: this is the main executable spec for `plugin.c`’s file-view lifetime rules.

## `sources/binutils-gdb/ld/testplug3.c`
Variant of the previous test plugin that releases the input file during `onclaim_file` instead of later. Key behavior is immediate `tv_release_input_file` after claiming and symbol registration. Integration role is validating that `plugin.c` tolerates early release from the claim hook. Risk/study: it deliberately probes a lifetime corner case that real plugins may mishandle.

## `sources/binutils-gdb/ld/testplug4.c`
Test plugin for `get_input_file`, `get_view`, `release_input_file`, and `get_symbols` using a richer symbol set (`def`, `weakdef`, `undef`, `common`) on `pr20070b.c`/`libpr20070.a`. It depends on `tv_get_symbols_v2` and GNU property/view fixtures. Integration role is checking symbol-resolution classification end to end. Main study point is the mapping between plugin-side symbol kinds and linker-computed `LDPR_*` outcomes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-all-optional-1.s`
AArch64 build-attributes merge fixture with only optional subsections. Uses `.aeabi_subsection` and `.aeabi_attribute` to define `gnu_testing_ba_{1,2,3,5}_*` values, mixing `uleb128` and `ntbs` encodings. Integrates with a sibling object to test optional-subsection AND/ADD merge behavior. Risk/study: correctness depends on linker attribute-merging rules, not standalone execution.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-all-optional-2.s`
Companion optional-subsection attribute fixture. It supplies alternate values for the same known subsections and introduces `gnu_testing_ba_4_MERGE_ADD`. Integration role is the second input for merge tests against `ba-1-all-optional-1.s`. Study note: compare subsection presence and values to see expected AND vs string-concatenation/add semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-1-mismatch-subsec-props-with-all-optional-1.s`
Negative fixture for subsection-property mismatches. Declares one required `uleb128` subsection and one optional `ntbs` subsection without values, so the linker should diagnose incompatible subsection metadata. Depends on assembler support for `.aeabi_subsection`. Risk/study: this isolates metadata mismatch rather than payload mismatch.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-1.s`
Fixture mixing known and unknown attribute tags inside known subsections. Uses tags `0/1` plus unknown `2/3` in both integer and string subsections. Integration role is verifying that unknown tags can coexist with known subsection schemas. Study note: linker behavior here is about preservation/merge of opaque attributes, not instruction code.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-attr-known-subsection-2.s`
Second input for the mixed-known/unknown-tag test. It changes unknown tags to `2/4` and values to force merge/disagreement behavior. Depends on the same `.aeabi_*` directives as the prior file. Risk/study: useful for seeing whether unknown-tag namespaces are merged independently of known tags.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-1.s`
Fixture mixing known subsections with private/unknown subsection names (`private_*`). It combines integer and string forms across known and unknown names. Integration role is testing linker handling of custom subsections alongside standardized ones. Risk is that behavior for private subsection names is implementation-defined and easy to regress.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-mix-unknown-and-known-subsections-2.s`
Companion input for mixed known/private subsections. It varies values and subsection membership (`private_3` vs `private_4`) to drive merge logic. Depends on the same build-attributes machinery. Study note: together with `-1`, it distinguishes “unknown subsection name” handling from “unknown tag in known subsection” handling.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-required-subsec-A-1.s`
Required-subsection fixture with `gnu_testing_ba_1_MERGE_AND` set to `1/0`. It is a baseline input for required-subsection matching tests. Depends only on `.aeabi_subsection`/`.aeabi_attribute`. Study note: when paired with matching or mismatching siblings, the linker should decide whether required subsection payloads are compatible.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-required-subsec-A-2.s`
Second copy of the same required-subsection payload as `A-1`. Integration role is the compatible-match case. Risk/study: useful as the “no diagnostic expected” baseline before comparing to `B.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-2-required-subsec-B.s`
Required-subsection mismatch input with value `1/1` instead of `1/0`. It is meant to fail or alter merge results when linked with `A-*`. Depends on AArch64 build-attribute merging rules. Study note: this isolates payload mismatch under identical subsection metadata.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-bti-1.s`
AArch64 feature-attribute fixture advertising `Tag_Feature_BTI = 1` plus a tiny call graph. Symbols `_start`, `foo`, and `bar` give the linker executable content to annotate. Integration role is testing propagation of BTI build attributes into final output or combined properties. Risk/study: behavior is about metadata merging, not branch correctness.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-bti-2.s`
Companion BTI-positive input with function `foo2` and included GNU property note fixture. It depends on `gnu-note-properties-selectable-*` to inject property notes in split or merged form. Integration role is testing attribute/property coexistence and merge. Study note: this helps check whether build attributes and `.note.gnu.property` agree.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-bti-via-gnu-props.s`
BTI-related fixture with no `.aeabi_attribute`, only executable code and GNU property note includes. Its role is to test BTI inference/merge coming purely from GNU properties. Risk/study: contrasts with the prior BTI files to separate attribute-origin from property-origin behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-gcs-1.s`
Analog of the BTI attribute test for `Tag_Feature_GCS = 1`. It supplies `_start` and direct calls to give the linker code sections to tag. Integration role is validating Guarded Control Stack feature merging. Study note: same structure as BTI/PAC fixtures, different feature bit.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-gcs-2.s`
Second GCS-positive input with GNU property note include and function `foo2`. It tests attribute-plus-property interactions for GCS. Risk/study: property encoding and attribute encoding must stay consistent across split and merged note forms.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-gcs-via-gnu-props.s`
GCS test input relying only on GNU properties, not build attributes. It pairs with GCS attribute fixtures to check whether the linker synthesizes or merges feature state correctly. Dependency is the selectable GNU property include. Study note: useful to compare against `ba-aarch64-1-gcs-1/2.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-no-bti.s`
Minimal attribute-only negative case with `Tag_Feature_BTI = 0`. No code, just metadata. Integration role is to ensure absence/zero-value BTI state merges as expected. Risk/study: tiny fixtures like this mainly test metadata defaults.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-no-gcs.s`
Minimal negative case for `Tag_Feature_GCS = 0`. Like the BTI file, it is pure metadata. Integration role is testing non-enabled GCS merges. Study note: compare with positive GCS fixtures for expected final feature bits.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-pac-1.s`
AArch64 PAC-positive build-attribute fixture with `_start` and calls. Uses `Tag_Feature_PAC = 1`. Integration role is merge testing for PAC capability metadata. Risk/study: program body is incidental; attribute propagation is the target.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-pac-2.s`
Second PAC-positive input that also emits GNU properties through an include file. It is used to test consistency between PAC build attributes and GNU property notes. Study note: split vs merged note forms matter to parser coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-pac-via-gnu-props.s`
PAC test fixture based only on GNU properties, with function `foo3`. Integration role is separating property-origin PAC state from `.aeabi_attribute` PAC state. Risk/study: useful when debugging synthesis between note and attribute domains.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-1.s`
Required-subsection fixture for `aeabi_pauthabi` plus optional `aeabi_feature_and_bits`. It advertises BTI/PAC features and a required PAuth platform/schema tuple `(0x0, 0x1)`. Integration role is validating required-subsection matching for pointer-auth ABI metadata. Risk is rigid matching: small value changes should be diagnosable.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-2.s`
Companion required-subsection input with same PAuth ABI tuple but different feature bits (`PAC = 0`). It tests whether optional feature mismatches are tolerated while required subsection contents still match. Study note: compare against file 1 to see separation between subsection classes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-3.s`
Required-subsection input changing `Tag_PAuth_Schema` to `0x0` while keeping BTI/PAC enabled. It is the incompatible-value case for required PAuth ABI metadata. Integration role is to trigger mismatch diagnostics or merge refusal. Risk/study: required subsection semantics are stricter than optional feature bits.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-4.s`
Duplicate of the prior required-subsection payload, likely used as a compatible pair for that alternate schema. It helps distinguish “same alternate schema” from “mismatched schema” outcomes. Study note: expected behavior depends on which files are linked together in the harness.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-mismatch-1.s`
Explicit required-subsection mismatch using unusual PAuth values `0xdead`/`0xbeef`. It also keeps BTI/PAC enabled, so the failure target is the required `aeabi_pauthabi` payload. Risk/study: intentionally nonstandard values make diagnosis easy to spot.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-required-subsection-mismatch-2.s`
Metadata-mismatch negative case at the subsection-definition level: `aeabi_feature_and_bits` becomes required and `aeabi_pauthabi` becomes optional `ntbs`. It tests linker validation of subsection properties, not just attribute values. Study note: this is the strongest malformed-input case in this subset.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-unknown-tag.s`
Small fixture combining known `Tag_Feature_BTI` and raw tag `4` in `aeabi_feature_and_bits`. Integration role is checking tolerance/preservation of unknown tags inside a known subsection. Risk/study: behavior for unknown tags is easy to break when schema tables change.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/ba-aarch64-1-void.s`
Control input with executable code and no build attributes. Symbol `foo1` gives a code section to combine with attribute-bearing objects. Integration role is testing defaults when metadata is absent. Study note: this is the “no attributes present” baseline.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-maskable-merged.inc`
Assembler include that emits one merged `.note.gnu.property` record with AArch64 feature bits BTI/PAC/GCS, masking bits via `__mask_property_*`. Key constants are `GNU_PROPERTY_AARCH64_FEATURE_1_AND` and the three feature-bit masks. Integration role is reusable test payload for merged-note emission. Risk/study: exact note layout/alignment is ABI-sensitive.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-maskable-split.inc`
Variant include that emits separate property notes per unmasked feature instead of one merged note. It covers parser/linker handling of repeated GNU property entries. Study note: compare against the merged include to understand whether the linker canonicalizes split notes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-merged.inc`
Merged GNU property note include whose enabled bits are selected by `__property_*` macros rather than masked out. It is reusable scaffolding for feature-specific tests. Integration role is property generation under positive selection. Risk/study: unlike the maskable include, default here is zero until a feature macro is defined.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/build-attributes/gnu-note-properties-selectable-split.inc`
Split-note version of the selectable include. It emits one note each for `__property_bti__`, `__property_pac__`, and `__property_gcs__` if enabled. Study note: useful for verifying that selection and splitting interact correctly and do not accidentally depend on note order.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-2.s`
Executable-side AArch64 copy-relocation stimulus combining data and text references to `global_a`..`global_d`. It uses absolute, page-relative, and PC-relative forms in `.data.rel.ro` and `main` to drive copy-reloc decisions against `copy-reloc-so.s`. Risk/study: comments encode the expected linker policy, especially that AArch64 lacks dynamic linker support for some PC-relative cases.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-eliminate.s`
Minimal copy-reloc elimination fixture: one `.data.rel.ro` pointer `p` to `global_a`. Integration role is likely checking that copy relocs can be optimized away or reduced under certain link modes. Study note: no code path, just relocation shape.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe.s`
Simplest executable-side copy-reloc input using four `movz/movk` absolute relocations against `global_a`. It depends on a DSO definition from `copy-reloc-so.s`. Integration role is baseline copy-relocation generation for text references. Risk/study: instruction sequence intentionally spans `abs_g0..g3`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-so.s`
Shared-object side providing object definitions `global_a`..`global_d`. These symbols are referenced by the `copy-reloc-exe*` fixtures. Integration role is to force the executable linker to choose between GOT, direct relocation, and copy relocation. Study note: values are just recognizable sentinels.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/dt-memtag.s`
Tiny AArch64 input for testing `DT_AARCH64_MEMTAG_MODE`. Symbol `foo` self-references with `.xword foo`, creating a dynamic relocation candidate in text. Integration role is loader-note/dynamic-tag coverage rather than functional code. Risk/study: extremely small, so most behavior comes from linker options/scripts.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/dt_textrel.s`
Text-relocation stimulus with `.rodata` pointer `p` to common symbol `x`. It depends on the linker deciding that relocation against read-only data implies `DT_TEXTREL` or related diagnostics. Study note: the `.cpu` line just selects a generic capable architecture.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-bar.s`
AArch64 CFI fixture for `.eh_frame` merging, defining `__longjmp` with one distinct `.cfi_offset d11, 8` point. It pairs with `eh-frame-foo.s`. Integration role is stressing linker folding/merge of long common CFI instruction prefixes. Risk/study: actual instructions matter less than the CFI stream shape.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/eh-frame-foo.s`
Companion CFI fixture whose `.eh_frame` differs later (`.cfi_offset d10, 8`) after a long common prefix. It also defines `_start`. Study note: the embedded comment explains the exact buffer-overflow scenario being tested in the linker’s EH-frame merge logic.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112-overflow.s`
Overflow case for `R_AARCH64_TLSLE_LDST8_TPREL_LO12`-style relocation via `ldrsb ... #:tprel_lo12:v2`. `v1` is padded to 4096 bytes so `v2` lands just past the low-12-bit limit. Integration role is negative relocation-range testing. Study note: many `emit-relocs-*overflow.s` files follow this exact size-boundary pattern.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112.s`
Non-overflow counterpart for `ldrsb ... #:tprel_lo12:v2` with compact TLS layout. It validates normal relocation emission for the checked low-12 TLS access form. Dependency is assembler TLS relocation syntax. Study note: compare directly with the overflow variant to see the sole boundary condition.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-113.s`
Non-checking (`_nc`) TLS low-12 `ldrsb` test. Symbol `v2` is oversized, but `v3` should still avoid overflow diagnostics when accessed with `#:tprel_lo12_nc`. Integration role is proving that `_nc` relocations suppress range checking. Risk/study: comments encode expected linker behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-114-overflow.s`
Overflow case for signed-halfword TLS low-12 relocation using `ldrsh ... #:tprel_lo12:v2`. Layout pushes `v2` past the valid checked offset. Study note: same pattern as `112`, different access width/reloc flavor.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-114.s`
Valid `ldrsh` checked `#:tprel_lo12` TLS relocation example. It gives the linker a simple, in-range relocation to emit. Integration role is the positive baseline for `114-overflow.s`. Risk/study: width-specific relocation classes matter here.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-115.s`
`ldrsh` `_nc` low-12 TLS relocation test with oversized `v2` and safe `v3`. It verifies that unchecked relocation forms do not diagnose the large offset. Study note: same semantic pair as `113`, but for halfword load/store classes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-116-overflow.s`
Overflow fixture for `ldrsw ... #:tprel_lo12:v2`. `v2` is forced just out of range. Integration role is checked low-12 TLS relocation error coverage for word-sign-extending loads. Risk/study: the boundary is relocation-width specific.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-116.s`
Positive `ldrsw` checked TLS low-12 relocation case. It pairs directly with `116-overflow.s`. Study note: this subset repeatedly separates “can assemble” from “linker must diagnose” behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-117.s`
Unchecked `ldrsw ... #:tprel_lo12_nc` TLS relocation example with large `v2` and follow-up `v3`. It ensures the linker still emits relocations without overflow diagnostics for `_nc`. Integration role is range-check policy coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-118-overflow.s`
Overflow case for 64-bit load with checked `#:tprel_lo12:v2`. Padding puts `v2` beyond the valid low-12 slot. Study note: this exercises the checked eight-byte access relocation flavor.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-118.s`
In-range 64-bit TLS low-12 relocation using `ldr x0, [x9, #:tprel_lo12:v2]`. It is the positive companion to `118-overflow.s`. Integration role is ordinary relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-119.s`
Unchecked 64-bit TLS low-12 relocation via `#:tprel_lo12_nc` with oversized `v2` and normal `v3`. It tests `_nc` semantics for the 64-bit load class. Study note: comments explicitly state no overflow should be issued for `v3`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-22.s`
Simple PREL relocation fixture using `movz w13, :prel_g0:foo1` and `foo2`. It depends on linker emission of lower-16 PC-relative relocations. Integration role is raw relocation encoding coverage. Risk/study: symbols are undefined here by design.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-23.s`
PREL relocation fixture for `:prel_g0_nc:` and `:prel_g1:` forms. It complements `emit-relocs-22.s` by covering the unchecked lower half and next 16-bit slice. Study note: these tiny files exist to produce relocation records, not runnable programs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-257.s`
Mixed data/text relocation emitter using `.word/.xword/.hword` references to `tempy*`. It exercises absolute data relocations while keeping some unrelated instructions for section content. Integration role is relocation-table shape testing. Risk/study: addends like `tempy3+8` check nonzero offsets.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-258.s`
Small literal-pool relocation fixture with `ldr x0, .L1` and `.word dummy`. It likely tests relocation size/overflow handling for a 32-bit data word referencing code. Study note: symbol `dummy` is both the function label and relocation target.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-259.s`
Like `258.s`, but uses `.hword dummy` to force a 16-bit relocation-sized datum. Integration role is relocation-size diagnostics or emission behavior for halfword references. Risk/study: easily overflows on real addresses, so harness expectations matter.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-260.s`
Tests relocations against `_GOT_ - .` with `.word`, `.xword`, and `.hword`, including addends. It targets GOT-relative absolute-data relocation handling. Study note: the `.hword` with `+0x500` likely drives range/error behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-262.s`
Similar GOT-relative data relocation fixture, but both `.hword` entries use unmodified `_GOT_ - .`. It is a non-overflow/control variant of `260.s`. Integration role is ensuring smaller-width GOT-relative relocations still emit correctly when in range.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-263.s`
Absolute `movz` relocation emitter for `:abs_g0:` against `tempy`, `tempy2`, `tempy3`. It depends on linker production of lower-16 absolute relocation types. Study note: extra `and` instructions just provide surrounding text bytes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-264.s`
Unchecked lower-16 absolute relocation fixture using `:abs_g0_nc:`. Integration role is to distinguish checked and unchecked relocation variants. Risk/study: these files are best read as a relocation taxonomy.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-265.s`
Absolute `:abs_g1:` relocation coverage for the next 16-bit chunk of symbol addresses. It pairs with adjacent files covering `_nc`, `g2`, and `g3`. Study note: all `tempy*` symbols are external test targets.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-266.s`
Absolute `:abs_g1_nc:` relocation stimulus. Integration role is unchecked second-slice emission testing. Risk/study: same structure as `265.s`, different relocation encoding.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-267.s`
Absolute `:abs_g2:` relocation fixture. It pushes coverage up into higher address slices. Study note: useful when auditing the full `MOVZ/MOVK` relocation family.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-268.s`
Unchecked `:abs_g2_nc:` variant. It complements `267.s`. Integration role is raw relocation emission rather than control-flow semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-269.s`
Highest-slice absolute relocation test using `:abs_g3:`. It ensures the linker emits top-chunk absolute relocations. Study note: in practice this covers the final `MOVZ` slice in 64-bit address materialization.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-270-overflow.s`
Overflow test for signed lower-16 absolute relocation `:abs_g0_s:`. Two symbols are used so one can cross the signed range boundary. Integration role is negative diagnostic coverage. Risk/study: `_s` forms are signed and therefore stricter than plain `g0`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-270.s`
Positive `:abs_g0_s:` signed-lower relocation case. It validates normal emission for the signed variant. Study note: compare directly with the overflow sibling.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-271-overflow.s`
Overflow fixture for signed `:abs_g1_s:` relocation. It is the second-slice signed counterpart to `270-overflow.s`. Integration role is range-check coverage for higher slices.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-271.s`
Non-overflow `:abs_g1_s:` relocation example. It is the baseline for the signed second-slice form. Study note: these signed-slice tests matter for addend/sign-extension handling.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-272-overflow.s`
Overflow fixture for signed `:abs_g2_s:` relocation. It completes the signed-slice overflow trio. Integration role is negative testing of higher-order address chunks.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-272.s`
Positive `:abs_g2_s:` relocation example. It pairs with `272-overflow.s`. Study note: no `g3_s` file appears here; coverage stops at the slices where signed forms exist.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-273.s`
Literal-load relocation fixture using `ldr xN, tempy*`. It exercises AArch64 literal relocation generation rather than data words or address-materialization sequences. Risk/study: literal loads create PC-relative relocations on separate literal entries.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-274.s`
`adr` relocation emitter for `tempy*`. It targets direct PC-relative address relocations. Study note: this is the single-instruction low-range counterpart to the `adrp` tests.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-275.s`
`adrp` relocation emitter for page-relative references to `tempy*`. It covers page-high relocation generation. Integration role is baseline `ADR_PREL_PG_HI21`-style emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-276.s`
Second `adrp`-based page-relative fixture, likely used with different harness options or symbol definitions than `275.s`. Visible code matches the same relocation class. Study note: testsuite often duplicates tiny emitters to pair with distinct drivers.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-277.s`
Low-12 add relocation fixture using `add xN, x3, #:lo12:tempy*`. It complements `adrp` inputs to form full page+offset sequences. Risk/study: linker must keep addend/section semantics consistent with the page-high relocation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-278.s`
Byte-load low-12 relocation emitter using `ldr bN, [x3, #:lo12:tempy*]`. It exercises low-12 load/store relocation classes for byte accesses. Study note: width-specific relocation encodings are the whole point.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-279.s`
TBZ/TBNZ branch-bit relocation fixture. It uses `tbz`/`tbnz` to `target` and `target2` with addends, covering bit-test branch relocation emission. Risk/study: one operand uses out-of-range bit indices (`40`, `56`) to probe assembler/linker acceptance semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-28.s`
GOT page-low14 relocation fixture with `adrp _GLOBAL_OFFSET_TABLE_` and `ldr ... #:gotpage_lo14:global*`. Integration role is emission of GOT-page load relocations. Study note: these are distinct from `:got_lo12:` forms.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-280.s`
Conditional branch relocation emitter using two `beq` targets, one with `+16`. It covers `B.cond` PC-relative relocations and addends. Study note: minimal but enough to produce relocation entries.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-282.s`
Unconditional branch relocation emitter using `b target` and `b target+16`. Integration role is testing `JUMP26` relocation emission. Risk/study: later farcall tests cover range/veneer behavior; this one is only about emitted relocs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-283.s`
Call relocation emitter using `bl target` and `bl target+16`. It covers `CALL26` relocation generation. Study note: compare with `282.s` for call vs jump behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-284.s`
Halfword-load low-12 relocation fixture using `ldr hN, [x3, #:lo12:tempy*]`. Integration role is width-specific load relocation coverage. Risk/study: same pattern as byte/word/dword/Qword variants.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-285.s`
Word-load low-12 relocation emitter using `ldr wN, [x3, #:lo12:tempy*]`. It tests the 32-bit access relocation class. Study note: tightly paired with `284.s` and `286.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-286.s`
64-bit load low-12 relocation emitter using `ldr xN, [x3, #:lo12:tempy*]`. It is the positive non-TLS counterpart of several TLS low-12 tests. Integration role is ordinary section-relative relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-287-overflow.s`
Overflow case for `:prel_g0:` PC-relative lower-slice relocation. It references two symbols to force at least one out-of-range situation. Study note: negative PREL-slice diagnostics mirror the ABS-slice families.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-287.s`
Non-overflow `:prel_g0:` relocation baseline. It ensures ordinary lower-slice PC-relative relocation emission. Risk/study: undefined external targets are intentional.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-288.s`
Unchecked `movk xN, :prel_g0_nc:tempy*` relocation emitter. It covers the next instruction in a multi-slice PC-relative address materialization sequence. Study note: `_nc` again means no range checking.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-289-overflow.s`
Overflow test for `:prel_g1:` relocation. It is the second-slice PC-relative checked case. Integration role is diagnostic coverage for the PREL `g1` slice.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-289.s`
Positive `:prel_g1:` relocation input. It complements `289-overflow.s`. Study note: same minimal pattern as the other checked-slice files.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-290.s`
Unchecked `:prel_g1_nc:` relocation example using `movk`. It tests emission without range validation. Integration role is coverage of the PREL relocation family.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-291-overflow.s`
Overflow case for `:prel_g2:` relocation. It extends PC-relative slice testing to the third chunk. Study note: these overflow files mostly differ only in relocation mnemonic.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-291.s`
Positive `:prel_g2:` relocation emitter. It pairs with the overflow case and completes the checked PREL slices shown here. Risk/study: final address computation is linker-only.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-292.s`
Unchecked `:prel_g2_nc:` relocation fixture. It mirrors the ABS and TLS `_nc` coverage pattern. Study note: used to verify relocation type selection, not execution.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-293.s`
Highest-slice PC-relative relocation emitter using `:prel_g3:`. It ensures the linker can emit top-chunk PREL relocations. Integration role is completing the PREL `MOVZ` family.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-299.s`
128-bit vector-load low-12 relocation fixture with `ldr qN, [x3, #:lo12:tempy*]`. It covers the Q-register load/store relocation class. Study note: same pattern as byte/half/word/xword files, but for SIMD width.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-301.s`
GOTOFF relocation test using a runtime-computed GOT base from `.Lgot` and `movk #:gotoff_g0_nc:` against `global*`. Integration role is emitting local-GOT-offset relocation slices. Risk/study: combines literal `.dword _GLOBAL_OFFSET_TABLE_ - .` with dynamic register computation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-302.s`
Second GOTOFF relocation test using `movz #:gotoff_g1:` slices. It complements `301.s` by covering a different chunk of the GOTOFF encoding. Study note: both rely on a manually formed GOT base.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-309.s`
Test for `R_AARCH64_GOT_LD_PREL19` range requirements. It defines `src` and uses `ldr x0, :got:src`, with comments documenting the valid `G(S)-P` interval. Integration role is GOT literal relocation emission/range testing.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-310.s`
Low-15 GOTOFF load relocation fixture using `ldr [x1, #:gotoff_lo15:global*]`. It covers another GOT-offset addressing form. Study note: unlike the `movz/movk` GOTOFF files, this exercises direct memory operands.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-311.s`
Mixed page-relative relocation emitter including `adrp :got:gempy`. It combines ordinary `adrp tempy*` with GOT-page addressing. Integration role is coverage of `R_AARCH64_ADR_GOT_PAGE` alongside normal page relocs. Risk/study: local vs GOT symbol treatment can differ during GC and relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-312.s`
Combined literal and `:got_lo12:` load relocations against common symbols `jempy/gempy/lempy`. It checks GOT low-12 load emission next to ordinary literal loads. Study note: several symbols allow local/global/common distinctions in the harness.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-313.s`
GOT page-low15 relocation test using `#:gotpage_lo15:` loads. It is analogous to `emit-relocs-28.s` but with the low15 variant. Integration role is relocation-type coverage for another addressing form.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-515.s`
TLS General Dynamic large-model relocation fixture. It builds a GOT base from `.Lgot`, uses `movz #:tlsgd_g1:` then calls `__tls_get_addr`. Integration role is emitting large-model TLSGD slice relocations. Risk/study: the call/nop pattern is the usual relaxation target shape.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-516.s`
Companion large-model TLSGD low-slice unchecked relocation test using `movk #:tlsgd_g0_nc:` for `var` and `dummy`. It checks relocation emission across multiple symbols. Study note: useful when validating linker handling of repeated TLSGD low-slice relocs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-523.s`
TLS Local Dynamic `dtprel_g2` large-offset emitter. `v1` is 64 KiB so `v2` exercises the high 16-bit DTPREL chunk with `movk x29, #:dtprel_g2:v2`. Integration role is DTPREL slice relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-524.s`
DTPREL `g1` slice relocation test with the same 64 KiB TLS layout. It pairs with `523.s` and `525.s`. Study note: these files walk the DTPREL relocation family one slice at a time.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-525.s`
Unchecked DTPREL low-middle slice test using `#:dtprel_g1_nc:`. Integration role is non-checking DTPREL relocation emission. Risk/study: same big-offset layout ensures the high bits are nontrivial.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-526-overflow.s`
Overflow case for checked `#:dtprel_g0:` relocation. TLS layout pushes `v2` past the low-slice checked range. Integration role is negative DTPREL diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-526.s`
Positive `#:dtprel_g0:` relocation case with a compact TLS layout. It is the non-overflow baseline for the previous file. Study note: same mnemonic, only layout changes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-527.s`
Unchecked `#:dtprel_g0_nc:` relocation emitter. Integration role is coverage of the non-checking low DTPREL slice. Risk/study: expected to tolerate values outside the checked variant’s range.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-528-overflow.s`
Overflow case for `add x20, x9, #:dtprel_hi12:v2` with a 16 MiB TLS gap. It tests checked DTPREL high-12 add relocations. Study note: size choice is specifically tuned to exceed the encoded range.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-528.s`
Valid `#:dtprel_hi12:` add relocation example with a smaller TLS gap. It is the positive companion to the overflow file. Integration role is confirming normal emission of DTPREL high-12 add relocs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-529-overflow.s`
Overflow case for checked `#:dtprel_lo12:` add relocation. `v2` is placed beyond the low-12 limit. Study note: many DTPREL/TPREL families mirror each other exactly.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-529.s`
Positive checked `#:dtprel_lo12:` add relocation. It is the normal-emission baseline for `529-overflow.s`. Risk/study: layout simplicity keeps the relocation class isolated.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-530.s`
Unchecked `#:dtprel_lo12_nc:` add relocation example. Integration role is `_nc` behavior coverage for DTPREL add relocs. Study note: compare with `529.s` for the same instruction shape.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-531-overflow.s`
Overflow case for checked DTPREL low-12 byte-load relocation `ldrsb ... #:dtprel_lo12:v2`. It follows the same pattern as TPREL low-12 overflow tests. Study note: DTPREL and TPREL suites are intentionally parallel.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-531.s`
Positive DTPREL `ldrsb` low-12 relocation case. It validates ordinary emission for the checked byte-load form. Integration role is the baseline for `531-overflow.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-532.s`
Unchecked DTPREL byte-load low-12 relocation with large `v2` and safe `v3`. It ensures no overflow on `_nc` forms. Study note: comments make expected harness behavior explicit.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-533-overflow.s`
Overflow case for checked DTPREL halfword-load relocation `ldrsh`. Integration role is negative coverage for that width class. Risk/study: identical structure to other low-12 checked overflow inputs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-533.s`
Positive checked DTPREL halfword-load relocation. It pairs with `533-overflow.s`. Study note: width-specific variants ensure each relocation enum is exercised.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-534.s`
Unchecked DTPREL halfword-load low-12 example. Integration role is `_nc` coverage for the halfword access class. Study note: oversized `v2` plus normal `v3` again distinguish checked from unchecked semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-535-overflow.s`
Overflow case for checked DTPREL word-sign-extending load `ldrsw`. It forces an out-of-range low-12 checked relocation. Study note: mirrors `116-overflow.s` in the DTPREL family.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-535.s`
Positive checked DTPREL `ldrsw` low-12 relocation. It is the baseline for the previous overflow file. Integration role is standard relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-536.s`
Unchecked DTPREL `ldrsw ... #:dtprel_lo12_nc:` relocation with large `v2`. It tests `_nc` suppression of overflow diagnostics for the word class. Study note: same structure as the TPREL counterparts.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-537-overflow.s`
Overflow case for checked DTPREL 64-bit load low-12 relocation. `v2` is placed just past the valid range. Integration role is negative testing for the 8-byte access class.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-537.s`
Positive DTPREL 64-bit load low-12 relocation. It provides the non-overflow companion to `537-overflow.s`. Study note: a compact TLS layout keeps only the relocation class under test.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-538.s`
Unchecked DTPREL 64-bit load low-12 relocation with oversized `v2` and safe `v3`. It validates unchecked behavior for the eight-byte class. Risk/study: comments again define expected linker diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-552-overflow.s`
Second TPREL byte-load checked overflow fixture, functionally parallel to `112-overflow.s`. It likely exists for another linker mode or driver variant. Study note: repeated numbering blocks often correspond to different `ld` options in the testsuite.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-552.s`
Positive counterpart for the second TPREL byte-load checked case. It emits `ldrsb ... #:tprel_lo12:v2` with an in-range TLS offset. Integration role is baseline relocation emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-553.s`
Unchecked second-block TPREL byte-load low-12 relocation. It mirrors `113.s` behavior. Study note: these duplicated families let the same relocation class be exercised under distinct test drivers.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-554-overflow.s`
Second-block overflow case for checked TPREL halfword-load relocation `ldrsh`. Integration role is negative diagnostic coverage. Risk/study: content parallels `114-overflow.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-554.s`
Positive TPREL halfword-load checked relocation in the second numbering block. It is the non-overflow baseline. Study note: identical code pattern, alternate harness context.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-555.s`
Unchecked TPREL halfword-load low-12 relocation in the second block. It checks that `_nc` remains non-diagnostic. Integration role is relocation-type duplication under different tests.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-556-overflow.s`
Second-block checked TPREL `ldrsw` overflow case. It is the negative partner for `556.s`. Study note: same semantics as `116-overflow.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-556.s`
Positive TPREL `ldrsw` checked relocation in the second block. Integration role is the normal emission case. Risk/study: only offset layout differs from overflow siblings.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-557.s`
Unchecked TPREL `ldrsw` low-12 relocation with large `v2` and safe `v3`. It mirrors `117.s`. Study note: repeated families reinforce `_nc` semantics across all widths.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-558-overflow.s`
Second-block checked TPREL 64-bit load overflow fixture. It tests `ldr x12, [x13, #:tprel_lo12:v2]` out of range. Integration role is negative eight-byte-class coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-558.s`
Positive second-block checked TPREL 64-bit load relocation. It is the normal-emission companion. Study note: same layout idea as `118.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-559.s`
Unchecked second-block TPREL 64-bit load low-12 relocation. It validates no-overflow behavior for `_nc`. Risk/study: comments specify the expected non-error on `v3`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-560.s`
Tiny branch-relocation emitter using `tbz` and `cbnz`. It provides coverage for test-and-branch and compare-and-branch relocation classes. Study note: minimal control-flow-only fixture.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-86-overflow.s`
Overflow case for checked `add w20, w9, #:dtprel_lo12:v2`. It is a 32-bit-register DTPREL add version of the low-12 boundary tests. Integration role is negative relocation-range coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-86.s`
Positive 32-bit-register checked `#:dtprel_lo12:` relocation. It is the normal-emission partner to `86-overflow.s`. Study note: 32-bit destination register uses a distinct relocation consumer pattern.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-87.s`
Simple DTPREL `g1` slice emitter with `movk x21, #:dtprel_g1:v1`. It covers another DTPREL address-materialization chunk. Risk/study: no overflow sibling shown here because the chosen layout is already in range.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-88-overflow.s`
Overflow case for checked `#:dtprel_g0:` with a 64 KiB TLS gap. It tests low-slice DTPREL range checking. Study note: analogous to `526-overflow.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-88.s`
Positive checked `#:dtprel_g0:` slice relocation. It is the in-range counterpart to the previous file. Integration role is baseline DTPREL low-slice emission.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-89.s`
Unchecked `#:dtprel_g0_nc:` slice emitter. It covers the non-checking low DTPREL chunk. Study note: paired with `88.*` for checked vs unchecked comparison.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-90-overflow.s`
Overflow case for checked `#:dtprel_hi12:` add relocation in 32-bit-register form. A huge `v1` size forces `v2` beyond the encodable high-12 range. Integration role is negative DTPREL-add testing.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-90.s`
Positive 32-bit-register checked `#:dtprel_hi12:` add relocation. It serves as the normal case for `90-overflow.s`. Study note: DTPREL high-12 range is tested separately from low-12.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-92.s`
Unchecked `add w20, w9, #:dtprel_lo12_nc:v2` relocation. It verifies non-checking low-12 DTPREL add behavior. Risk/study: very small fixture, entirely about relocation selection.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-bar.s`
Local-symbol addend fixture with string literal `.LC0`, data object `b`, and function `bar` addressing that literal via `adrp/add`. Integration role is checking relocation addends against local section symbols across both data and text. Study note: pairs with `emit-relocs-local-addend-foo.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-foo.s`
Companion local-addend fixture defining literal `.LC0`, object `a`, and function `foo`. It is used with `...-bar.s` to test local addend handling and potential merge/dedup behavior. Risk/study: local section symbols drive the interesting relocation cases.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs1.s`
Minimal unconditional branch relocation emitter with two `b` targets. It appears to be another control input for relocation emission or GC tests. Study note: duplicated simple emitters are common in the testsuite.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum835769.s`
Substantial AArch64 fixture for Cortex/A53 erratum 835769 handling. Functions `a1ldr`, `a5ldr`, `a6ldr`, and `a7str` create vulnerable instruction sequences involving post-indexed load/store and multiply/add patterns; `main` calls some of them. Integration role is linker workaround insertion/patching tests. Risks include intentionally odd duplicated symbol declarations and reliance on exact instruction adjacency.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-far.s`
Range-focused erratum 843419 fixture. `_start` is aligned to a page boundary, then uses `adrp x0, _start + 0x80000000` before a memory access sequence that should trigger or avoid workaround behavior depending on distance. Study note: “far” here refers to the ADPR page span.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419-near.s`
Near-range companion to the previous file, using `_start + 0x8000` instead of a huge offset. Integration role is distinguishing the threshold at which the erratum logic applies. Risk/study: exact offset choice matters more than program semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419.s`
Multi-section erratum fixture combining an `.e843419` sequence with `adrp/str` patterns and an `.e835769` sequence. It also lays out `data0`..`data6` with alignment comments to stress access-boundary cases. Integration role is testing multiple erratum workarounds and their interactions. Study note: section names and filler lengths are part of the specification.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum843419_tls_ie.s`
TLS Initial Exec version of the 843419 erratum pattern, using `adrp :gottprel:l_tlsievar` and `:gottprel_lo12:` in a far-branch section. Integration role is ensuring workaround logic handles TLS IE address sequences too. Risk/study: combines section-distance stress with TLS relocation classes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-defsym.s`
Tiny branch-range fixture for `b bar` where section placement is controlled externally, likely by linker script or `--defsym`. Integration role is testing far-branch handling for a plain jump relocation to a symbol value. Study note: comments document the intended section address.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-gsym.s`
Branch-to-global-symbol farcall test where `bar_gsym` is placed almost at the branch range limit. The comment states no veneer should be inserted for `JUMP26` to a global symbol because veneer clobbers `IP0/IP1`. Integration role is policy testing for non-call long jumps. Risk/study: the huge `.skip` is essential.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-none-function.s`
Far branch fixture targeting `bar` in a distant `.foo` section without an explicit function type. It checks how the linker treats non-function jump targets when range extension is needed. Study note: symbol type can affect veneer creation and diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-plt.s`
Out-of-range branch to external function `foo` with `.skip` used to force the PLT stub beyond `JUMP26` range. Integration role is ensuring a long-branch veneer is created for jump-to-PLT cases. Risk/study: unlike the global-symbol case, a veneer is expected.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b-section.s`
Far-branch test with two local function targets `bar` and `bar2` in distant section `.foo`. It checks section-based range extension behavior for plain `b`. Study note: multiple targets in one distant section help test veneer reuse/grouping.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-b.s`
Baseline far plain-branch test from `.text` to distant `.foo` function `bar`. Integration role is standard `JUMP26` range-extension coverage. Risk/study: compare with `farcall-bl.s` for call-specific behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-back.s`
Bidirectional far-branch/call fixture. `_start` branches/calls to three distant functions, and those functions branch back to `_start` or `_back`, stressing both forward and backward veneers. Integration role is range-extension robustness across multiple islands. Study note: spaces create carefully separated targets.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-defsym.s`
Call-range fixture using `bl bar` with target placement controlled externally. It covers `CALL26` range handling where the symbol may come from `--defsym` or script placement. Study note: contrasts with `farcall-b-defsym.s` because calls may legally use IP0/IP1-clobbering veneers.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-none-function.s`
Far `bl` to a symbol in distant `.foo` lacking a function type. Integration role is testing whether the linker still generates a call veneer for non-typed symbols. Risk/study: symbol type can influence stub style.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-plt.s`
Call to external `foo` placed out of range of a PLT stub by a large `.skip`. It checks that long-call veneers are emitted for `CALL26` to PLT. Study note: direct companion to `farcall-b-plt.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl-section.s`
Far call test to two functions `bar`/`bar2` in distant section `.foo`. Integration role is section-target `CALL26` range-extension coverage. Risk/study: can reveal stub reuse and placement issues.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-bl.s`
Baseline far-call test from `.text` to distant `.foo` function `bar`. It is the straightforward `CALL26` counterpart to `farcall-b.s`. Study note: usually expected to permit a veneer because calls may clobber interprocedural scratch regs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/farcall-group.s`
Grouped-section range-extension test. `_start` and `end` live in `.text.t1`/`.text.t4` separated by two 64 MiB filler sections, forcing both directions of `bl` across large grouped ranges. Integration role is veneer insertion across section groups. Risk/study: output section grouping strategy matters.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/func-in-so.s`
Minimal shared-object function definition `dec`. It is paired with callers such as `func-sym-hash-opt.s`. Integration role is providing a DSO-resolved function symbol for PLT/hash optimization tests. Study note: no relocation complexity in this file itself.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/func-sym-hash-opt.s`
Executable-side caller `main` that `bl dec`. It depends on `func-in-so.s` for the definition. Integration role is likely testing function symbol hash-table or PLT optimization behavior. Risk/study: very small, so link mode drives most interesting behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-hidden.s`
Hidden function definition `hidfn` used in garbage-collection/PLT tests. Visibility is the key configuration here. Integration role is making sure hidden functions do not keep or require PLT entries unnecessarily during `--gc-sections`. Study note: section reachability and visibility interact.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt-main.s`
Root `_start` for GC/PLT tests, calling external `foo` and defining global data `var`. Integration role is making selected code/data live so the linker can decide which PLT/GOT relocs survive GC. Risk/study: tiny file, but it establishes the reachability frontier.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt1.s`
Relocation-heavy text fragment `plt_relocs` using page-relative accesses to `var` plus `b bar` and `bl foo`. It is designed so GC must consider both data and code relocations. Study note: mixes PLT-like control transfers with ordinary address materialization.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt2.s`
Defines `bar` branching to `foo` and `foo` calling hidden `hidfn`. Integration role is secondary call graph for GC/PLT elimination tests. Risk/study: hidden callee visibility should affect PLT necessity.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-257.s`
GC-focused version of mixed absolute data relocations: `.xword tempy2` in text and `.word/.hword` references in `.data`. Integration role is checking section GC’s handling of relocation records in kept vs discarded sections. Study note: same relocation shapes as `emit-relocs-257.s`, different test intent.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-309.s`
GC test for `R_AARCH64_GOT_LD_PREL19` via `ldr x1, :got:sym309_notused`. Symbol `sym309_notused` is in common storage and likely should be discarded if unreferenced elsewhere. Integration role is ensuring GOT-related relocs are accounted for during GC.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-311.s`
GC test for `R_AARCH64_ADR_GOT_PAGE` using `adrp x3,:got:gempy`. It isolates a GOT-page relocation under section garbage collection. Study note: page-only references can be easy for GC logic to mishandle.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-312.s`
GC test for GOT low-12 load relocation `ldr x3, [x2, #:got_lo12:sym312_notused]`. It complements the prior GOT-page fixture. Risk/study: linker must keep or discard supporting GOT entries consistently with section liveness.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsdesc.s`
TLS Descriptor relocation GC fixture defining global and local TLS vars and two descriptor access sequences. It exercises `:tlsdesc`, `:tlsdesc_lo12`, `.tlsdesccall`, and `blr`. Integration role is ensuring GC and relocation retention work for both global and local TLSDESC forms. Study note: comments map each instruction to relocation types.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsgd.s`
TLS General Dynamic GC fixture for global and local TLS vars. It uses `:tlsgd:` plus `__tls_get_addr` calls. Integration role is checking GC treatment of TLSGD relocs and associated call edges. Risk/study: comments contain one small typo (`tldgdvar`) but intent is clear.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsie.s`
TLS Initial Exec GC fixture. It defines global/local TLS vars and loads GOTTPREL entries with `adrp`/`ldr`. Integration role is GC correctness for TLS IE relocations. Study note: no actual dereference after the GOT load, because relocation retention is the focus.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-tlsle.s`
TLS Local Exec GC fixture with both global and local TLS vars and four LE add forms each (`lo12`, `hi12`, shifted `hi12`, `lo12_nc`). Integration role is checking that GC preserves relocation-bearing live code across LE variants. Study note: comments enumerate relocation kinds explicitly.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-start.s`
Minimal `_start` root containing `nop`. It is a liveness anchor for `--gc-sections` tests. Integration role is to keep one section alive while other inputs may be discarded. Study note: behavior is entirely about section graph roots.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1-local.s`
Local-IFUNC alias test. Defines `foo` as `%gnu_indirect_function`, aliases `__GI_foo` locally, and calls that alias from `bar`. Integration role is checking local IFUNC call relocation handling without global symbol export. Risk/study: aliasing with `.set` is the interesting part.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-1.s`
Global/hidden alias version of the previous IFUNC test. `__GI_foo` is global and hidden, aliased to IFUNC `foo`, and called by `bar`. Integration role is resolving hidden aliases to IFUNC symbols correctly. Study note: hidden alias visibility affects PLT/GOT usage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-10.s`
Multi-section IFUNC test where `foo` both loads `ifunc` through GOT and calls it directly; data symbol `xxx` stores an address of `ifunc`. `ifunc` itself is not global. Integration role is verifying relocations and PLT/GOT handling for local IFUNC references from code and data. Risk/study: section splitting can affect linker relaxation and stub placement.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-11.s`
Variant of `ifunc-10.s` with `ifunc` declared global. It tests how symbol binding changes GOT/data/call relocations for an IFUNC definition. Study note: compare directly with `ifunc-10.s` to isolate export visibility effects.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-12.s`
IFUNC test where `foo` references and calls `ifunc`, but `foo` itself is not global. Integration role is further matrix coverage for local/global combinations of caller and IFUNC target. Risk/study: section and binding variations influence whether PLT or direct relocations are used.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-13a.s`
Data-reference half of a split IFUNC test. Function `foo` computes address of `xxx`, and `xxx` stores `.quad ifunc` defined elsewhere. Integration role is checking cross-file IFUNC data relocations. Study note: paired with `ifunc-13b.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-13b.s`
Definition half of the split IFUNC test, exporting global `%gnu_indirect_function` `ifunc`. It is intentionally tiny because `13a.s` carries the data relocation. Integration role is providing the target symbol under separate compilation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14a.s`
Caller-side hidden declaration test: `bar` calls `foo`, then marks `foo` hidden but leaves definition elsewhere. Integration role is checking relocation choice when a call target is hidden and later resolved to IFUNC. Study note: visibility is declared in a separate translation unit from the definition.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14b.s`
Defines global IFUNC `foo` for the hidden-caller tests. It supplies the actual `%gnu_indirect_function` body referenced by `14a.s` and `14c.s`. Risk/study: split declaration/definition can reveal symbol-table merging bugs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-14c.s`
Second caller-side file for the hidden IFUNC case, with function `xxx` calling hidden `foo`. Integration role is testing multiple caller sites to the same hidden IFUNC across objects. Study note: useful for verifying consistent relocation rewriting.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-15.s`
GOT-only IFUNC access test. `foo` loads `ifunc` via `:got:`/`#:got_lo12:` and returns; `ifunc` is a global IFUNC definition in the same file. Integration role is checking GOT relocation generation for IFUNC addresses without a call.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-16.s`
More complex IFUNC aliasing test. `fct` is a global IFUNC aliased to `resolve`, hidden `int_fct` aliases `fct`, `resolve` calls unresolved `ifunc`, and `g` calls `int_fct`. Integration role is exercising nested alias, hidden alias, and IFUNC call resolution. Risk/study: several layers of `.set` make symbol semantics subtle.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17a.s`
Main/executable side of a weak IFUNC-vs-common-symbol test. It defines multiple start symbols and a common object `foo`. Integration role is checking how a weak IFUNC definition in another object interacts with a common symbol. Study note: entry-point aliases keep the object linkable under varied startup expectations.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-17b.s`
Weak IFUNC definition of `foo` with size 1. It is paired with `ifunc-17a.s`. Integration role is testing precedence/diagnostics when a weak IFUNC competes with a common object symbol. Risk/study: this is a symbol-resolution corner case rather than a relocation one.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18a.s`
Data relocation fixture storing `.dc.a foo` in `foo_ptr`. Integration role is testing relocations to hidden IFUNC aliases defined elsewhere. Study note: type line has `foo_ptrt` vs `foo_ptr`, suggesting intentional minimalism or a typo tolerated by the assembler.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-18b.s`
Defines hidden global IFUNC `foo`, hidden alias `foo1 = foo`, and `bar` calling `foo1`. It is paired with `18a.s`. Integration role is checking that both code and data references to a hidden alias resolve correctly. Risk/study: alias visibility is the main variable.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-19a.s`
Data relocation fixture storing `.dc.a foo1` rather than `foo`. It pairs with `19b.s` to test direct references to an IFUNC alias symbol. Study note: subtle difference from `18a.s` is which symbol name is encoded in data.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-19b.s`
Same IFUNC/alias definition pattern as `18b.s`, providing hidden `foo` and hidden alias `foo1`. Integration role is the definition side for the `foo1` data-reference test. Risk/study: ensures alias symbols survive with the right type and binding.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-2-local.s`
Local IFUNC alias plus both call and address-materialization from `bar`. It tests calling `__GI_foo` and forming its address with `adrp/add` when the alias is local. Integration role is checking IFUNC address relocations in addition to call relocations.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-2.s`
Global hidden alias version of `ifunc-2-local.s`. `__GI_foo` is exported hidden, and `bar` both calls and addresses it. Study note: compare with the local version to see how symbol binding changes relocation lowering.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-20.s`
Single-file IFUNC test with both data and call references. `ifunc_ptr` stores `ifunc`, and `bar` calls `ifunc`. Integration role is making sure the linker handles mixed relocation kinds to a global IFUNC in one TU. Risk/study: good compact reference for IFUNC basics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-21.s`
Hidden global IFUNC accessed through GOT from `bar`. It checks that even hidden IFUNCs may still need specific GOT/IRELATIVE treatment. Study note: unlike ordinary hidden functions, IFUNC address fetches are special because of resolver indirection.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-22.s`
Global IFUNC test from an entry point `_start` plus a `.data` `.xword ifunc`. Integration role is mixed text/data IFUNC relocation coverage in an executable-like object. Risk/study: `_start` makes it a natural final-link input.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-3.s`
Protected alias variant: `__GI_foo` is global and `.protected`, aliased to IFUNC `foo`. `bar` calls `__GI_foo`. Integration role is checking protected-visibility semantics for IFUNC aliases. Study note: protected differs from hidden because symbol remains externally visible but binds locally.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-4.s`
Executable-start IFUNC call test. Defines global IFUNC `foo` and multiple entry-point aliases that `bl foo`. Integration role is ensuring startup code can call an IFUNC correctly. Risk/study: multiple global start symbols help various harnesses reuse the file.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-5-local.s`
Local IFUNC call plus GOT load of `foo` from startup aliases. It tests both call and address lookup for a non-global IFUNC. Study note: local binding may permit more aggressive local resolution than the global counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-5.s`
Global version of `ifunc-5-local.s`. Startup code calls `foo` and also loads it through the GOT. Integration role is verifying global IFUNC GOT handling in an executable context.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-6.s`
Protected global IFUNC `foo` called and loaded through the GOT from startup symbols. It covers protected-binding behavior for IFUNC references. Risk/study: protected IFUNC can be a tricky middle ground between local and preemptible.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-7.s`
Hidden global IFUNC `foo` called and GOT-loaded from startup symbols. Integration role is checking whether hidden visibility suppresses some dynamic indirection while preserving IFUNC semantics. Study note: compare with `5.s` and `6.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-8a.s`
Caller-only file loading `foo` through the GOT from startup aliases, with `foo` defined elsewhere. Integration role is one half of a split-file IFUNC GOT test. Risk/study: no direct call here, only address materialization.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-8b.s`
Definition half of the split GOT test, providing global IFUNC `foo`. It is paired with `8a.s`. Study note: intentionally minimal to isolate cross-object symbol semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-9.s`
IFUNC data-anchor test. Startup code addresses `.LANCHOR0`, and `.data` stores `.xword foo` where `foo` is an IFUNC. Integration role is testing how IFUNC relocations behave inside ordinary data anchors. Risk/study: local data anchor naming can affect relaxation but not intended semantics.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/implicit_got_section_1.s`
Single `.word _GLOBAL_OFFSET_TABLE_ - .` fixture. It tests whether referencing `_GLOBAL_OFFSET_TABLE_` implicitly creates or retains a GOT section. Integration role is linker section-synthesis behavior. Study note: extremely small but ABI-relevant.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/limit-b.s`
Maximum-range `b` branch test. Comments specify section placements so `bar` is at the edge of `JUMP26` encodability. Integration role is boundary testing without requiring a veneer. Risk/study: placement comments are part of the test contract.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/limit-bl.s`
Maximum-range `bl` boundary test, analogous to `limit-b.s`. It checks the exact positive edge of `CALL26` reachability. Study note: together they distinguish “still encodable” from the farcall fixtures that require veneers.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/mte-tagged-frame-bar.s`
CFI/MTE frame metadata fixture using `.cfi_mte_tagged_frame` in function `bar`. Integration role is testing linker preservation/merging of MTE-tagged-frame unwind info. Risk/study: compare with `mte-tagged-frame-foo.s`, which lacks the tagged-frame marker.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/mte-tagged-frame-foo.s`
Control CFI fixture without `.cfi_mte_tagged_frame`. It defines ordinary frame setup/teardown for `foo`. Integration role is baseline unwind metadata to contrast with tagged-frame behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-1.s`
Multi-section code-placement fixture for non-contiguous memory layouts. Functions `code1`..`code4` chain calls across `.code.1`..`.code.4`, with comments indicating intended memory regions RAML/RAMU/RAMZ. Integration role is linker script/memory-region placement and branch reachability testing. Risk/study: section names and sizes are the key inputs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-2.s`
Non-contiguous memory fixture with large `.bss.MY_BUF` and function `foo` loading its address from a literal. Integration role is checking placement of big BSS in sparse regions and relocation generation from text. Study note: the 100 KB size is intended to pressure memory-region selection.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3-ivt.s`
Interrupt-vector-table companion for non-contiguous memory tests. Defines `vector_table2`, `irqhandler2`, and a branch to `foo`. Integration role is separate vector-section placement and reachability under region scripts. Risk/study: `.vectors` alignment to 2 KB is deliberate.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3.s`
Larger non-contiguous memory scenario combining boot code, multiple vector tables, handlers, and code sections. Symbols `bootloader`, `vector_table1/3`, `code2/3/4`, and `foo` span `.boot`, `.vectors`, and `.code.*`. Integration role is stressing region assignment, duplicated section names, and branch connectivity. Study note: one `.vectors` declaration omits explicit attributes, which is part of the test.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/nto-stack-note.s`
QNX note-section fixture. `_start` is trivial; `.note` encodes vendor `"QNX"` and three words of payload. Integration role is testing linker handling of NTO/QNX-specific stack or OS notes. Risk/study: note layout must remain exact.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel-protected.s`
Protected-symbol PC-relative addressing test. It uses `adrp/add` against `protected_a`, `protected_b` (object), and `protected_c` (function), all marked `.protected`. Integration role is ensuring the linker treats protected definitions as locally bindable for PC-relative relocs. Study note: symbol type variation matters.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pcrel.s`
Broad PC-relative relocation fixture. It covers `adrp`, `adr`, literal `ldr`, `PREL16/32/64`, and contrasts global `global_a` with hidden `global_b`. Integration role is verifying that hidden definitions bind locally while ordinary globals may still require copy-reloc-aware treatment. Study note: the comment explicitly states the intended semantic distinction.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-a.s`
PIE-local-binding code-side fixture loading `_start` through a GOT low-12 access. Integration role is checking that self-references in PIE can bind locally instead of remaining dynamic. Study note: paired with a data-side reference in `pie-bind-locally-b.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pie-bind-locally-b.s`
Data-side PIE local-binding fixture storing `_start` in object `q`. It combines with the previous file to test local binding for code and data references to the executable’s own entry. Risk/study: `.data.rel` placement indicates a dynamic-relocation candidate.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/plt_mapping_symbol.s`
Small PLT/mapping-symbol test calling `__tls_get_addr`, then placing raw data `.xword 0xffee` in `.text`. Integration role is checking that inserted PLT code/mapping symbols do not confuse subsequent disassembly or section parsing. Study note: mixed code/data in `.text` is intentional.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pr17415.s`
Large TLS local-exec stress test. It places huge TLS object `ff`, smaller `i`, and in `main` computes TPREL addresses with `#:tprel_hi12:` and `#:tprel_lo12_nc:` while iterating. Integration role is reproducing PR17415 around large TLS offsets and relaxation/range handling. Risk/study: huge `.tbss` sizes are essential.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pr20402.s`
Two `.xword` references in `_start`, one to hidden `foo` and one to `bar`. Integration role is testing relocation/visibility semantics for hidden and non-hidden symbol references in text/data-like contexts. Study note: deliberately minimal reproducer for PR20402.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/pr22764.s`
Small absolute-symbol relocation reproducer with `.xword sym_abs1`, `.word sym_abs2`, and `.short sym_abs3` between `nop`s. Integration role is testing absolute relocation handling at multiple widths. Risk/study: width truncation or overflow is likely the bug target.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protected-data.s`
Protected data access test. Defines protected global object `var` and function `getaddr` that loads `var` via GOT. Integration role is checking whether protected data still goes through GOT or can bind locally in the chosen link mode. Study note: data symbol visibility is the central variable.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protected.s`
Minimal protected global object definition `global_a` with initial value. It is used by other tests that reference protected data. Integration role is providing a protected-definition side input. Risk/study: no code, only symbol binding metadata.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3a.s`
Far-branch BTI-protection fixture defining hidden `a_func` that branches to `b_func` and `extern_func`, then padding by `0x07000000`. Includes merged GNU properties. Integration role is testing BTI-aware veneer generation across huge distances. Study note: hidden symbols and distance both matter.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3b.s`
Second segment of the far BTI test. Defines hidden `b_func` after 16 MiB of padding, branches to `c_func` and `a_func`, then pads again and includes GNU properties. Integration role is multi-island distance and veneer behavior under BTI. Risk/study: placement is intentionally fragmented.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-3c.s`
Third segment defining hidden `c_func`, branching back to `a_func`, `b_func`, and `extern_func`, with GNU properties. It completes the three-way far-branch graph for BTI-protected code. Study note: together the trio stresses stub insertion while preserving BTI landing requirements.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far-opt.s`
BTI/PAC far-call optimization fixture. `_start` calls `foo`, `bar`, and `baz`; `foo`/`bar` in a far section call or branch to landing sites containing `bti`, `bti c/j/jc`, `paciasp`, and `pacibsp`. Integration role is ensuring veneers or direct branches choose valid landing pads under control-flow protection. Risk/study: exact target instruction kind is the whole test.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-far.s`
Simpler BTI far-call fixture with `_start`, `foo`, `bar`, and `baz`, plus GNU properties. It tests BTI-aware veneers without the extra landing-instruction matrix from `bti-far-opt.s`. Study note: baseline before optimization-specific cases.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-pac-plt.s`
Entry-point caller with GNU properties included, intended to test PLT generation when BTI/PAC properties are present. Calls external `foo` and `bar`. Integration role is checking that emitted PLT stubs carry compatible landing/authentication behavior. Risk/study: split vs merged property-note includes are both supported.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-plt-1.s`
BTI PLT caller baseline, structurally identical to `bti-pac-plt.s` but likely under different property macro definitions. Integration role is PLT stub BTI coverage. Study note: harness-defined macros differentiate BTI-only vs BTI+PAC cases.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-plt-2.s`
Secondary BTI-PLT caller `func2` invoking `foo2` and `bar2`, with GNU property notes. It is used with shared-library definitions carrying matching properties. Integration role is checking PLT behavior across a different symbol set.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/bti-plt-so.s`
Shared-library provider for BTI/PAC PLT tests, defining functions `foo` and `bar` plus GNU properties. Integration role is the DSO side whose exported functions require protected PLT entries in callers. Study note: function bodies are unimportant; note properties are.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs-so.s`
Shared-library provider for GCS PLT/property tests, exporting `foo2` and `bar2` with GNU properties. Integration role is analogous to `bti-plt-so.s` but for GCS. Risk/study: comments are absent, so the note include is the main signal.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs-so2.s`
Second GCS shared-library provider exporting `foo3` and `bar3`. Integration role is additional DSO-side input for mixed-property or no-GCS scenarios. Study note: nearly identical bodies keep symbol/property differences isolated.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs.s`
Executable-side GCS property test. `_start` calls `foo` and includes selectable GNU properties, with macro typo `__splitted_gnu_properties__` controlling include choice. Integration role is checking GCS property propagation. Risk/study: the macro name difference may itself be part of the test harness assumptions.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gcs2.s`
Function `foo` plus hand-written `.note.gnu.property` emission gated by `__property_gcs__`. It is a direct property-encoding fixture for GCS without reusable includes. Study note: helpful when studying raw note layout.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-note-properties-maskable-merged.inc`
Protection-tests copy of the merged maskable GNU property include. Same purpose as the build-attributes copy: emit one `.note.gnu.property` record with selectable BTI/PAC/GCS bits masked out. Integration role is shared scaffolding for protection tests. Risk/study: duplicated copies can drift.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-note-properties-maskable-split.inc`
Protection-tests split-note include for maskable GNU properties. It emits one property note per unmasked feature. Study note: used to validate parsing/canonicalization of repeated property notes under protection-related link paths.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-note-properties-selectable-merged.inc`
Protection-tests merged selectable property include. Enables bits only when `__property_*` macros are set. Integration role is reusable note generation for BTI/PAC/GCS protected-link scenarios.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-note-properties-selectable-split.inc`
Protection-tests split selectable property include. It emits separate notes for selected features. Study note: same ABI layout as the build-attributes counterpart, duplicated for local testdir independence.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-properties-all.s`
Self-contained file that emits all three AArch64 feature bits in one GNU property note and calls `foo` from `_start`. Integration role is an “all protections enabled” baseline. Risk/study: note constants are spelled out here instead of using includes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-properties-maskable.s`
Function-provider fixture whose note payload comes from the maskable include. Integration role is testing how masked-out feature bits affect merged outputs. Study note: caller symbols are secondary; property macros from the harness drive behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/gnu-properties-selectable.s`
Function-provider fixture whose note payload comes from the selectable include. It is the positive-selection counterpart to `gnu-properties-maskable.s`. Study note: compare outputs under different macro definitions to understand note synthesis.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/nogcs.s`
Plain function `foo3` with no GNU property note. Integration role is a control input for GCS tests where one object lacks the property. Risk/study: absence of properties is as important as presence for merge behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/property-bti-pac1.s`
Caller-side property fixture using the maskable include. `_start` calls `foo`; actual enabled bits depend on harness macros. Integration role is testing BTI/PAC property combinations from an executable. Study note: pair with `property-bti-pac2.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/property-bti-pac2.s`
Provider-side property fixture using selectable include, defining `foo`. Integration role is matching/contrasting note properties with `property-bti-pac1.s`. Risk/study: callable function body is incidental.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/protections/property-bti-pac4.s`
Simple compiled-looking AArch64 file with functions `f` and `main`, but no explicit property note include. Integration role is likely a “no property note emitted” or compiler-generated baseline. Study note: unlike most fixtures here, it includes `.file` and `.note.GNU-stack`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-abs-relative.s`
Data relocation fixture with object `a` holding constants and `local_foo + 0xca`. Integration role is testing absolute RELA handling for local symbol addends in writable data. Study note: placement of `local_foo` in `.rodata` makes the relocation nontrivial.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/rela-idempotent.s`
Explicit `.reloc` test showing RELA relocations must ignore existing contents at the relocation site. Symbols `l` and `q` are initialized with nonzero data, then self-relocated with addends. Integration role is validating idempotent application semantics. Risk/study: this is a precise ABI-behavior check.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relasz.s`
Function `func` loads `foo` through GOT then dereferences it. Integration role is likely testing relocation section sizing/counts involving GOT loads and an additional memory read. Study note: tiny but produces both text and data relocation consequences in final links.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/reloc-overflow-1.s`
Reproducer for ADRP/LO12 relocation overflow involving common symbols from another file. Function `dec` does `adrp var_2` plus `ldr [#:lo12:var_2]`. Integration role is half of a two-file overflow case, paired with `reloc-overflow-2.s`. Study note: generated-compiler style suggests a bug report reduction.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/reloc-overflow-2.s`
Second half of the relocation overflow reproducer, declaring commons `var_1..var_3`. It supplies the symbol layout that makes `reloc-overflow-1.s` interesting. Study note: no code, just symbol allocation order/spacing.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relocs-1027-symbolic-func.s`
Function-pointer relocation fixture defining function `tempy` and object `tempy_ptr` initialized to its address in `.data.rel`. Integration role is testing symbolic function relocations in writable data. Study note: separation of function and pointer object makes symbol type explicit.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-align-ilp32.s`
ILP32 `DT_RELR` packing fixture with many differently aligned `.word foo` relative relocations. Labels like `double_*`, `single_*`, and `big` create runs the linker can or cannot compress. Integration role is RELR encoder/decoder correctness under 32-bit entries. Risk/study: padding bytes deliberately break alignment patterns.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-align.s`
LP64 version of the RELR alignment/packing fixture using `.xword foo`. It tests the same compression logic for 64-bit relative relocations. Study note: compare with the ILP32 file for entry-size effects.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-data.s`
Data-heavy `DT_RELR` fixture distinguishing local, hidden, global, absolute, weak-undef, and `_DYNAMIC` references in aligned vs unaligned sections. Integration role is verifying which relative relocations can be packed and which must stay explicit. Risk/study: comments note unaligned sections are currently not packed.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-discard.s`
`DT_RELR` plus discarded-section test. It creates `.discard.*` sections with GOT and data references to various symbol kinds. Integration role is ensuring discarded relocations do not pollute RELR packing or dynamic relocation tables. Study note: covers both GOT and ordinary data references.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-got.s`
GOT-reference fixture for RELR-enabled links. `_start` loads GOT entries for local, hidden, global, absolute, weak-undef, and `_DYNAMIC` symbols. Integration role is checking interaction between GOT relocation generation and RELR packing. Risk/study: absolute symbol through `:got:` is a useful corner case.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-text.s`
Textrel + RELR fixture where hidden `foo` stores its own address as `.xword foo` in `.text`. Integration role is checking that RELR and `DT_TEXTREL` coexist or are diagnosed properly. Study note: self-reference in executable text is the simplest way to force the condition.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/sframe-bar.s`
Small `.cfi_startproc` fragment used for SFrame generation/merge tests, with a conditional branch to `foo`. Integration role is giving the linker a simple unwindable function with a control transfer. Study note: no prologue/epilogue complexity, unlike EH-frame tests.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/sframe-foo.s`
Companion SFrame fixture containing a longer arithmetic sequence under `.cfi_startproc`. It provides a second unwindable function body for SFrame emission or merge validation. Risk/study: code body length may affect frame row generation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/start.s`
Minimal `_start` `nop` file. It is a generic root or executable anchor in many tests. Integration role is simply to make a linkable program entry.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-debug.s`
Debug-info TLS relocation fixture. In `.debug_info`, it emits `%dtprel(var)` and `%dtprel(var+1)` for TLS symbol `var` placed at offset 8. Integration role is ensuring TLS relocations inside debug sections are handled correctly. Study note: debug sections are non-alloc but still relocation-bearing.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-desc-ie.s`
Mixed TLS Desc and IE access test. `v2` is accessed with plain GD-like TLSDESC that should not relax; `v1` is accessed via TLSDESC and IE, and comments expect TLSDESC-GD to relax to IE. Integration role is TLS relaxation correctness. Risk/study: the file explicitly documents expected relaxation outcomes.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-gd-symbolic.s`
TLS relaxation test under `-Bsymbolic`. It defines `tlsdescvar*`, uses a TLSDESC access for one symbol and GOTTPREL IE access for another, with comments stating no extra relaxation should happen. Integration role is verifying that `-Bsymbolic` changes preemption but not all relaxation opportunities.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-large-desc.s`
Large-model TLSDESC sequence using GOT base in `x18`, `#:tlsdesc_off_g1:`/`g0_nc`, `.tlsdescldr`, `.tlsdescadd`, and `.tlsdesccall`. Integration role is large-model descriptor relocation emission. Study note: this is the long-form equivalent of tiny/small TLSDESC tests.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-large-ie.s`
Large-model Initial Exec TLS access. It builds a GOT base from `.Lgot`, loads a `gottprel` entry using `g1/g0_nc` slices, adds `tpidr_el0`, then uses the address. Integration role is IE large-model relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-all.s`
Comprehensive TLS relaxation scenario combining TLSDESC, TLSGD, and IE references to multiple symbols in one function. Integration role is testing the linker’s ability to relax several access models together and keep semantics correct. Risk/study: this is a high-value study file for AArch64 TLS optimization logic.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-ie-2.s`
Local-symbol TLS relaxation test where IE access to `y` appears before a TLSDESC-style access to the same symbol; comments expect the latter to relax to IE. Integration role is proving cross-reference-based relaxation even when the sequences are different shapes. Study note: good reproducer for nonlocal optimization logic.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-ie.s`
Minimal TLSGD-to-IE relaxation candidate: `:tlsgd:var`, `__tls_get_addr`, then load. Integration role is the simplest positive case for GD-to-IE relaxation. Risk/study: relies entirely on link mode and symbol binding.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gd-le.s`
TLSGD-to-LE relaxation candidate with local `var` in `.tdata`. It should allow stronger relaxation than the IE case. Study note: local definition is the critical difference from `tls-relax-gd-ie.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie-2.s`
Non-consecutive TLSDESC-to-IE relaxation test. `adrp`, `ldr`, `add`, and `.tlsdesccall` are separated by `nop`s to ensure the optimizer can still recognize the pattern. Integration role is robustness of pattern matching. Risk/study: spacing is intentional.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-ie.s`
Minimal TLSDESC-to-IE relaxation candidate. It accesses `var` through TLSDESC, then adds `tpidr_el0` and loads from the result. Integration role is basic descriptor relaxation coverage. Study note: one oddity is `blr x1` after loading into `x17`, which may be intentional for bug reproduction or harness assembly behavior.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-le-2.s`
Non-consecutive TLSDESC-to-LE relaxation test with local `var` and several `nop`s between pattern elements. Integration role is verifying linker pattern matching beyond adjacent instructions. Study note: local TLS symbol enables LE relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-gdesc-le.s`
Minimal TLSDESC-to-LE relaxation candidate using local `var` in `.tdata`. It is the compact counterpart to the non-consecutive variant. Risk/study: local definition should permit the strongest relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-2.s`
Non-consecutive IE-to-LE relaxation test. It separates `mrs`, `adrp`, `ldr`, `add`, and final load with `nop`s. Integration role is proving that relaxation recognizers are not tied to contiguous instruction sequences. Study note: good pattern-matching stress case.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-3.s`
IE-to-LE relaxation test using arbitrary registers (`x2`, `x15`) instead of canonical ones. Integration role is ensuring register-choice flexibility in the linker’s matcher. Risk/study: valuable because simplistic optimizers often hardcode register numbers.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le-4.s`
Global-symbol IE-to-LE relaxation test for `.tbss` symbol `x`. `_start` performs a standard IE sequence. Integration role is checking whether a global but non-preemptible symbol in the final executable can still relax to LE. Study note: comments explain intent clearly.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ie-le.s`
Minimal IE-to-LE relaxation candidate with local `var` in `.tdata`. It is the compact baseline for the IE-to-LE family. Risk/study: compare with the arbitrary-register and spaced-out variants.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-desc-ie.s`
Large-model TLSDESC-to-IE relaxation candidate using `.tlsdescldr`/`.tlsdescadd` plus GOT base in `x18`. Integration role is ensuring large-model descriptor accesses can also relax. Study note: structurally mirrors `tls-large-desc.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-desc-le.s`
Large-model TLSDESC-to-LE relaxation candidate with local `var` in `.tdata`. It is the strongest large-model relaxation case. Risk/study: useful for verifying that large-model sequences are optimized, not just emitted.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-gd-ie.s`
Large-model TLSGD-to-IE relaxation candidate. It forms a GOT base from `.Lgot`, uses `tlsgd_g1/g0_nc`, calls `__tls_get_addr`, then loads from the returned address. Integration role is large-model GD relaxation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-large-gd-le.s`
Large-model TLSGD-to-LE relaxation candidate with local `var`. It is the large-model counterpart to `tls-relax-gd-le.s`. Study note: local definition should allow full elimination of dynamic TLS lookup.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-small.s`
Small-model TLS Local Dynamic to Local Exec relaxation candidate. `main` performs `:tlsldm:` via `adrp/add`, calls `__tls_get_addr`, then adds `#:dtprel_hi12:` and `#:dtprel_lo12_nc:` for `global_a0`. Integration role is LD-to-LE relaxation testing under page-based model. Study note: compiler-like structure makes final rewritten code easy to inspect.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-relax-ld-le-tiny.s`
Tiny-model TLSLDM-to-LE relaxation candidate using `adr :tlsldm:global_a0` instead of `adrp/add`. Integration role is the tiny-code-model counterpart to the small-model test. Risk/study: linkers often have separate relaxers per code model.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-sharedlib.s`
Shared-library-side TLS provider defining global TLS variable `var` in `.tdata`. Integration role is the DSO input for many TLS access-model tests. Study note: tiny by design; symbol binding and section type are the only important parts.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-small-ld.s`
Small-model TLS Local Dynamic relocation emitter. It uses `add x1, x2, #:tlsldm_lo12_nc:dummy` and `adrp x0, :tlsldm:dummy`. Integration role is raw emission of TLSLDM relocations. Study note: comment names the BFD relocation kinds explicitly.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-desc-ie.s`
Tiny-model TLSDESC access to external `var` with `ldr`/`adr` plus `.tlsdesccall`. Integration role is TLSDESC tiny-model emission and possible IE relaxation. Study note: no TLS definition is present here, so relaxation depends on other inputs.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-desc-le.s`
Tiny-model TLSDESC-to-LE candidate with local `.tbss` `var`. It is the local-definition companion to `tls-tiny-desc-ie.s`. Risk/study: shows the most compact descriptor sequence the linker may rewrite.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-desc.s`
Tiny-model TLSDESC access to global `var`. Integration role is the generic/no-relaxation baseline among tiny descriptor tests. Study note: good reference for the raw tiny TLSDESC pattern.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-gd-ie.s`
Tiny-model TLSGD access to external `var` using `adr x0, :tlsgd:var` and `__tls_get_addr`. Integration role is tiny TLSGD emission and IE-relaxation candidate. Risk/study: no local definition means weaker relaxation opportunities.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-gd-le.s`
Tiny-model TLSGD-to-LE candidate with local `.tbss` `var`. It is the strongest tiny-model GD relaxation case. Study note: pairs naturally with `tls-tiny-gd-ie.s`.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-gd.s`
Generic tiny-model TLSGD access to global `var`. Integration role is baseline tiny TLSGD emission. Study note: used when the harness wants a non-local TLS target.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ie.s`
Tiny-model Initial Exec TLS access to local `v1` using `ldr x0, #:gottprel:v1`. Integration role is emission and possible IE-to-LE relaxation coverage for the tiny model. Risk/study: tiny IE uses a distinct syntax from page-based IE.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-tiny-ld.s`
Tiny-model TLS Local Dynamic emitter using `adr x0, :tlsldm:dummy`. Integration role is raw emission of `BFD_RELOC_AARCH64_TLSLD_ADR_PREL21`. Study note: no `__tls_get_addr` call is needed to observe the relocation.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle-symbol-offset.s`
TLS Local Exec symbol-plus-addend test. After 4096 bytes of `.tbss` padding, it computes the address of `a+48` using `#:tprel_hi12:` and `#:tprel_lo12_nc:`. Integration role is validating addends against TLS symbols, especially within aggregate/object layouts. Risk/study: the addend is the key feature.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tlsle.s`
Extensive TPREL relocation-range matrix. It defines many `.tbss` symbols at carefully chosen offsets and emits `movz/movk` sequences for `tprel_g1/g0_nc` and `tprel_g2/g1_nc/g0_nc` variants across boundary values. Integration role is exhaustive TLS Local Exec relocation encoding/range coverage. Study note: this is one of the densest relocation study files in the subset.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_add_lo12_overflow.s`
Overflow reproducer for `tprel_add_lo12`. Local TLS object `ff` is sized to the documented maximum (`4096 - 16`), then `i` pushes the access past the limit and `main` does `add x0, x0, #:tprel_lo12:i`. Integration role is boundary diagnostics. Study note: comment explains the TCB-header adjustment.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tprel_g2_overflow.s`
Huge TLS object overflow test for `movz x0, #:tprel_g2:i`. `ff` is enormous (`2^49` scale), forcing `i` beyond the top encodable TPREL slice range. Integration role is negative testing for the highest TPREL slice. Risk/study: `.zero` size is the whole test.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/undef-tls.s`
Undefined TLS-symbol test. Function `get` forms both TPREL and DTPREL addresses to undefined `tls` and `dtl`. Integration role is diagnostics or dynamic-relocation handling for unresolved TLS references. Study note: no definitions are present by design.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/variant_pcs-1.s`
AArch64 Variant PCS metadata test. It marks several symbols with `.variant_pcs`, mixes global/default/hidden/local and IFUNC/base variants, then issues calls between all combinations. Integration role is checking propagation and diagnostics around variant PCS mismatches and symbol typing. Study note: symbol taxonomy is the core content.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/variant_pcs-2.s`
Companion Variant PCS test using a different set of local/local-ifunc names (`f_spec_local2`, `f_spec_local2_ifunc`, etc.) and fewer explicit type declarations for global defaults. Integration role is cross-object or merge-behavior coverage for Variant PCS attributes. Risk/study: compare with file 1 for which symbols carry the metadata.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-tls.s`
Weak TLS test. Function `get` computes both TPREL and DTPREL addresses; `dtl` is global weak and `tls` is weak. Integration role is checking linker handling of weak undefined TLS references. Study note: weak TLS semantics differ from ordinary weak symbol resolution.

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/weak-undefined.s`
Broad weak-undefined relocation fixture. `main` branches, calls, literal-loads, `adr`, `adrp`, and `add :lo12:` against weak undefined `foo`. Integration role is validating how many relocation kinds can legally target unresolved weak symbols. Risk/study: this is a useful survey file.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/align.s`
Alpha placement helper that page-aligns `.data` and `.text` to 4 KiB. It integrates with TLS/GOT tests to bias addresses into predictable ranges. Study note: this file is about layout determinism, not behavior.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/emptygot.s`
Alpha GOT test with `_start` doing `lda $0, foo($29) !gprel` and `foo` in `.sbss`. Integration role is checking behavior when a GOT might otherwise be empty. Risk/study: Alpha GP-relative semantics are the interesting part.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsbin.s`
Alpha executable-side TLS access matrix. `_start` uses `rduniq`, IE accesses to global and exec-local symbols, LE accesses via `!tprel`, `!tprelhi/lo`, and another IE-like load. Integration role is end-to-end TLS relocation behavior in a final executable. Study note: pairs with `tlsbinpic.s` and `tlslib.s`.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsbin.td`
Testsuite descriptor for the Alpha TLS executable case. It lists sources, linker mode `-melf64alpha`, `objdump` command, and expected `.tdata` contents. Integration role is expected-output metadata, not runtime code. Risk/study: useful for understanding how the preceding TLS files are composed.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsbinpic.s`
Alpha PIC/shared-like TLS producer and accessor. Defines global, local, and hidden TLS data plus function `fn2` exercising GD, GD-to-local, LD, LD with multiple vars, and GOTDTPREL accesses. Integration role is relocation generation across Alpha TLS models. Risk/study: comments map each sequence to its relocation flavor.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsg.s`
Alpha debug-section TLS relocation test. It defines TLS object `a` in `.tbss` and emits `.quad a !dtprel` in `.debug_foobar`. Integration role is handling TLS relocations in non-alloc debug data. Study note: tiny but ABI-specific.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlslib.s`
Alpha shared-library TLS data provider plus dummy `__tls_get_addr`. It defines global TLS symbols `sG1..sG8` in `.tdata`. Integration role is the library side for TLS PIC/executable tests. Study note: stub `__tls_get_addr` keeps tests self-contained.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlspic.td`
Testsuite descriptor for Alpha shared-library TLS PIC case. It lists sources, `-shared -melf64alpha`, `objdump` invocation, and expected `.tdata` bytes. Integration role is harness metadata. Risk/study: expected output reveals symbol ordering across multiple sources.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlspic1.s`
Alpha PIC TLS access matrix defining global/local/hidden TLS vars and function `fn1`. It exercises GD, GD-to-hidden, LD, LD with multiple vars, IE to global, and IE to local/hidden. Integration role is broad relocation coverage under PIC/shared linking. Study note: paired with `tlspic2.s` for additional hidden TLS symbols.

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlspic2.s`
Supplementary Alpha `.tbss` provider defining hidden `sH1..sH8`. It supports the LD/GOTDTPREL references in `tlspic1.s`. Integration role is purely symbol provisioning and layout.

## `sources/binutils-gdb/ld/testsuite/ld-arc/arclinux-nps.s`
ARC Linux NPS linker-symbol reference fixture. `_start` loads many `_cmem_*` and `_fmt_slot*_{start,end}` symbols. Integration role is verifying linker-script-defined special-memory symbols for the NPS target. Study note: no logic beyond symbol references.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-0.s`
ARC attribute-merge input for CPU `em` with `Tag_ARC_ISA_config = "CD"`. Integration role is one side of an attribute compatibility/merge test. Study note: pairs with `attr-merge-0e.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-0e.s`
Companion ARC attribute fixture using `.cpu ARC700`. It provides a distinct baseline CPU attribute set. Integration role is negative or alternate merge coverage versus `attr-merge-0.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-1.s`
ARC attribute fixture for `em` with ISA config `"DPFP,SPFP"`. Integration role is testing merge semantics for multiple FPU-related ISA strings. Study note: likely compared against `attr-merge-1e.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-1e.s`
Companion ARC attribute file setting ISA config `"FPUS"`. It creates a potentially incompatible or reducible FPU attribute combination. Risk/study: string-valued ARC attributes have target-specific merge rules.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-2.s`
ARC attribute fixture with ABI OS version `5` on CPU `em`. Integration role is testing merge/diagnostic behavior for `Tag_ARC_ABI_osver`. Study note: pure metadata file.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-3.s`
ARC attribute baseline selecting CPU `HS`. It is paired with another CPU selection to test incompatibility or promotion rules. Study note: only CPU choice matters.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-3e.s`
Companion CPU-selection file using `quarkse_em`. Integration role is CPU-family merge testing against `HS`. Risk/study: mixed core families may be rejected or require a common denominator.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-4.s`
ARC attribute fixture setting ISA config `"FPUS"` on CPU `em`. Integration role is another attribute-merge case, likely with a different peer in the harness. Study note: useful as a single-feature FPU marker.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-5a.s`
ARC EM attribute file with ISA config `"FPUDA,CD"` and multiply option `6`. Integration role is one half of a richer attribute merge case. Study note: combining ISA config and MPY option makes this more representative than earlier tiny files.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-5b.s`
Companion ARC EM attribute file with ISA config `"FPUDA,CD,BS"`. It omits the explicit multiply attribute, forcing merge logic to infer compatibility from ISA config strings. Risk/study: test is about normalization of overlapping attribute sources.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-6a.s`
ARC “MWDT-like” attribute bundle including ATR version, SDA, enum size, CPU variation, MPY option, OS version, and empty CPU name. Integration role is testing merge between toolchains with different attribute sets. Study note: comments explain provenance.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-merge-6b.s`
ARC “GCC-like” attribute bundle with PCS config, CPU variation/name, OS version, ISA config, and ATR version. It complements `6a.s`. Risk/study: likely used to verify that linker can reconcile heterogeneous producer metadata.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-quarkse.s`
ARC QuarkSE-specific instruction fixture: `.cpu quarkse_em` and `dsp_fp_cmp`. Integration role is checking accepted instruction-set/attribute combinations and linker attribute propagation. Study note: one instruction is enough to force the CPU requirement.

## `sources/binutils-gdb/ld/testsuite/ld-arc/attr-quarkse2.s`
Contrasting ARC EM fixture with `fscmp`, which may require different FPU capabilities. Integration role is likely negative testing against QuarkSE-specific attributes. Risk/study: useful when diagnosing CPU-feature mismatches.

## `sources/binutils-gdb/ld/testsuite/ld-arc/got-01.s`
ARC GOT relocation fixture. `_start` uses `ld r0, [pcl, foo@gotpc]`. Integration role is emission of ARC GOTPC relocations. Study note: simple but ABI-specific syntax.

## `sources/binutils-gdb/ld/testsuite/ld-arc/got-weak.s`
ARC GOT relocation test against weak symbol `symb`, using `@symb@gotpc`. Integration role is checking weak-undefined handling for ARC GOT references. Risk/study: weak GOT entries are a recurring linker corner case.

## `sources/binutils-gdb/ld/testsuite/ld-arc/jli-overflow.s`
Massive ARC JLI table stress test generated via macro `jlifunc`. It defines over a thousand functions, `jli_s` call sites, and COMDAT `.jlitab` entries `__jli.funcN`. Integration role is overflow/scalability testing for JLI table generation and branch reachability. Study note: macro structure is the important readable part; the repetition is intentional load.

## `sources/binutils-gdb/ld/testsuite/ld-arc/jli-simple.s`
Minimal ARC JLI example. `test` calls `__jli.foo` and `__jli.bar`, and a COMDAT `.jlitab` section provides branch stubs to local functions. Integration role is baseline JLI relocation/table behavior. Study note: good small reference before reading the overflow case.

## `sources/binutils-gdb/ld/testsuite/ld-arc/nps-1.s`
ARC NPS instruction fixture using `xldb/xldw/xld/xstb/xstw/xst` against `foo`. Integration role is testing relocations or instruction acceptance for NPS memory operations. Study note: symbol `foo` is undefined here because relocation emission is the goal.

## `sources/binutils-gdb/ld/testsuite/ld-arc/relax-local-pic.s`
ARC local-PIC relaxation test. `_start` loads `a_in_other_thread` via GOTPC then stores through it; the symbol is actually defined locally in `.data`. Integration role is checking whether the linker can relax a GOT indirection to local access under PIC. Risk/study: symbol name hints at thread-local assumptions, but visible code is ordinary data.

## `sources/binutils-gdb/ld/testsuite/ld-arc/sda-relocs.s`
ARC small-data-area relocation matrix against symbol `a` in `.sbss`. It covers many load/store/add forms with `@a@sda`, including `LD2`, `LD1`, `LD`, `LDST`, and `SDA32_ME`. Integration role is broad SDA relocation coverage. Study note: inline comments name the expected BFD relocation classes.

## `sources/binutils-gdb/ld/testsuite/ld-arc/tls-dtpoff.s`
ARC TLS DTP offset test. It performs `add_s r0,r0,@palette@dtpoff+2048` and defines TLS object `palette` in `.tbss`. Integration role is checking that the linker resolves `@dtpoff` addends correctly. Study note: comment says “palette is resolved by the linker,” which is the whole point.

## `sources/binutils-gdb/ld/testsuite/ld-arc/tls_gd-01.s`
ARC TLS General Dynamic relocation emitter. `_start` computes `@baz@tlsgd` and `@bar@tlsgd` relative to `pcl`. Integration role is raw TLSGD relocation coverage for ARC. Risk/study: no definitions present by design.

## `sources/binutils-gdb/ld/testsuite/ld-arc/tls_ie-01.s`
ARC TLS Initial Exec fixture with `.tls_common foo` and `.tls_common bar`, then `ld ... @foo@tlsie` and `@bar@tlsie`. Integration role is IE relocation emission against TLS commons. Study note: `.tls_common` itself is a target-relevant feature here.

## `sources/binutils-gdb/ld/testsuite/ld-archive/a.s`
Archive-cycle fixture defining data symbol `aa` initialized to address of `bb`. Integration role is one node in mutual-reference archive extraction tests. Study note: these `ld-archive` files are about archive member selection, not code.

## `sources/binutils-gdb/ld/testsuite/ld-archive/abc.s`
Archive fixture defining text symbol `ff` and data symbol `cc` pointing to `aa` and `bb`. Integration role is a multi-reference archive member to test extraction order. Risk/study: mixed text/data presence may affect member usefulness.

## `sources/binutils-gdb/ld/testsuite/ld-archive/abcde.s`
Archive fixture with `ff` and data symbol `ee` pointing to `aa` and `cc`. It extends the reference graph used in archive resolution tests. Study note: name hints at progressively larger dependency chains.

## `sources/binutils-gdb/ld/testsuite/ld-archive/b.s`
Companion archive-cycle node defining `bb` pointing back to `aa`. Integration role is simple circular-reference coverage. Risk/study: archives expose one-pass extraction corner cases here.

## `sources/binutils-gdb/ld/testsuite/ld-archive/c.s`
Archive node defining `cc` pointing to `dd`. It is part of another cyclic or chained extraction scenario. Study note: pairs with `d.s`.

## `sources/binutils-gdb/ld/testsuite/ld-archive/d.s`
Archive node defining `dd` pointing to `cc`, completing the `c`/`d` cycle. Integration role is circular archive resolution testing. Risk/study: no code; symbol graph alone matters.

## `sources/binutils-gdb/ld/testsuite/ld-archive/x.s`
Simple archive member defining `xx` initialized to zero. Integration role is a trivial nondependent member for archive-selection tests. Study note: often used as a control member that should not be pulled in.

## `sources/binutils-gdb/ld/testsuite/ld-archive/y.s`
Simple archive member defining `yy` initialized to zero. It mirrors `x.s` as another inert archive member. Study note: useful for checking that unrelated members stay unextracted.

## `sources/binutils-gdb/ld/testsuite/ld-arm/abs-call-1.s`
ARM/Thumb absolute-branch fixture. It defines absolute symbol `foo = 0x100000` and emits ARM and Thumb `bl`, `b`, and `blx` to that address/value. Integration role is testing relocation or direct encoding of absolute call/jump targets across instruction sets. Risk/study: comment notes a GAS limitation for one Thumb form.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arch-v6.s`
ARM EABI attribute fixture selecting `arm1136jfs` and raw-name attribute `"arch_v6"`. Integration role is CPU-attribute merge/diagnostic coverage. Study note: metadata-only file.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arch-v6k.s`
ARM attribute fixture selecting `mpcore` and raw-name `"arch_v6k"`. It complements the prior v6 baseline. Study note: useful for architecture-version merge distinctions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arch-v6t2.s`
ARM attribute fixture selecting `arm1156t2f-s` and raw-name `"arch_v6t2"`. Integration role is another CPU/profile merge case. Risk/study: only EABI metadata is significant.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-app-abs32.s`
ARM executable-side ABS32 relocation test. `_start` loads `.Lval`, which stores `lib_func1`, and defines `app_func2`. Integration role is checking absolute data relocations from app to library code. Study note: stack frame boilerplate is incidental.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-app-movw.s`
ARM MOVW/MOVT relocation test against `data_obj` and `lib_func1`. Integration role is checking split 16-bit relocation handling for data and function symbols. Risk/study: relies on Armv6T2-capable relocation support.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-app.s`
ARM executable-side call/data relocation fixture. `_start` calls `app_func`, which calls `lib_func1`; `.data` stores `data_obj`. Integration role is app-vs-library relocation behavior, likely with PIE/shared/static variants. Study note: `app_func2` is the library callback target.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-be8.s`
ARM BE8 mixed ARM/Thumb/data fixture. Defines ARM function `arm`, Thumb function `thumb`, a Thumb call `bl thumb`, and word data `0x12345678`. Integration role is testing BE8 instruction/data endianness handling and mapping symbols. Risk/study: mixed-state code in one section is the point.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-call1.s`
ARM/Thumb interworking call/jump matrix from `_start`. It issues `bl`, `blx`, `b`, and conditional `blne` to ARM and Thumb targets, plus a local Thumb label. Integration role is relocation and interworking stub generation. Study note: pairs with `arm-call2.s` definitions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-call2.s`
Definition side for the interworking matrix: ARM function `arm` and Thumb functions `t1`, `t2`, `t5`, with nested calls and `blx _start`. Integration role is cross-state symbol resolution and stub insertion coverage. Risk/study: includes both local Thumb calls and calls back into ARM state.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib-plt-2a.s`
Tiny ARM function definition `foo`. Integration role is one half of a PLT-related data-reference test. Study note: paired with `arm-lib-plt-2b.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib-plt-2b.s`
Data-only ARM fixture storing address of `foo`. Integration role is checking PLT/data relocation behavior for function pointers. Risk/study: no code, only a function-address relocation.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib-plt32.s`
ARM library-side PLT32 test. `lib_func1` calls `app_func2(PLT)` explicitly; `lib_func2` is inert. Integration role is ensuring PLT-marked call relocations are emitted/handled distinctly. Study note: explicit `(PLT)` makes intent obvious.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-lib.s`
ARM library-side baseline without explicit PLT syntax. `lib_func1` calls `app_func2`, `lib_func2` is inert, and global object `data_obj` is defined. Integration role is counterpart to app-side fixtures for ordinary shared/static relocations.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-movwt.s`
Rich ARM/Thumb MOVW/MOVT relocation matrix across state changes and far section placement. It materializes absolute and relative addresses between `arm1`, `thumb1`, `arm2`, and `thumb2`. Integration role is relocation correctness across ISA state, code models, and section distances. Study note: one of the best ARM study files in this subset.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-pic-veneer.s`
ARM-to-Thumb PIC veneer test. `_start` in ARM state branches to Thumb function `foo`. Integration role is ensuring the linker inserts the correct interworking veneer under PIC when a plain `b` crosses state. Study note: very small reproducer.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel31.s`
ARM `R_ARM_REL31` relocation test using `.rel31` directives in custom sections `.before` and `.after`. It references `foo` and `_start` with base values `0` and `1`. Integration role is explicit relocation-format testing. Risk/study: this is assembler-directive driven, not instruction driven.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-rel32.s`
ARM `R_ARM_REL32`-related fixture. Function `foo` branches to `foo(PLT)`, and `.data` stores `foo-.` plus an addended variant. Integration role is testing relative relocations in both code and data. Study note: combines PLT and raw expression forms.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-static-app.s`
Static-link baseline app. `_start` calls `app_func`, which calls `app_func2`; all are local. Integration role is contrasting with app/library shared-link tests where PLT/GOT may appear. Risk/study: same function skeleton as `arm-app.s`, different symbol resolution context.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-target1.s`
Explicit `R_ARM_TARGET1` relocation test using `.word foo(target1)`. Integration role is checking ARM target-specific relocation semantics. Study note: metadata-like assembler expression is the entire payload.

## `sources/binutils-gdb/ld/testsuite/ld-arm/arm-target2.s`
Explicit `R_ARM_TARGET2` relocation test with several addended forms of `foo(target2)`. Integration role is validating how the linker applies different addends and large constants to TARGET2 relocations. Risk/study: excellent compact survey for this relocation kind.

## `sources/binutils-gdb/ld/testsuite/ld-arm/armv4-bx.s`
ARMv4 instruction-acceptance/relocation fixture using `bx lr`, `bx r0`, and `bxeq r0`. Integration role is checking linker behavior or diagnostics for `bx` on architecture v4. Study note: may interact with interworking assumptions.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-10a.s`
ARM attribute file for `armv8-m.base`, explicitly setting `Tag_CPU_arch = 16` and profile `'M'`. Integration role is architecture/profile merge testing. Study note: metadata-only.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-10b-dsp.s`
ARM attribute file for `armv8-m.main` with DSP extension enabled. Integration role is checking merge/promotion between base and mainline with DSP capabilities. Risk/study: DSP extension bit is the distinguishing attribute.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-10b.s`
Same as previous but without DSP extension. It provides a cleaner `v8-M.main` comparison point. Study note: paired combinations likely test whether DSP is preserved, dropped, or diagnosed.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-11a.s`
ARM attribute fixture for `armv8-a`, but comment says `Tag_CPU_arch`/profile represent `v8 || v8-R` with profile `'S'`. Integration role is testing merge rules between generalized v8 and v8-R. Risk/study: profile `'S'` is notable.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-11b.s`
Companion `armv8-r` attribute file with `Tag_CPU_arch = 15`, profile `'R'`. It is used against `11a.s` to see whether the linker chooses the more specific R profile. Study note: purely metadata.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-12a.s`
ARM attribute file on `armv8-r` CPU but explicit tags for `v7-R`. Integration role is testing compatibility or promotion from v7-R to v8-R. Study note: intentional mismatch between `.arch` and explicit EABI tags is the interesting part.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-12b.s`
Companion file explicitly tagging `v8-R`. It provides the comparison point for the prior v7-R-tagged input. Risk/study: reveals how much the linker trusts explicit tags vs `.arch`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-13a.s`
ARM attribute file for `armv8-m.main` tagged as `v8-M.mainline`. Integration role is one side of a v8-M vs v8.1-M merge test. Study note: profile `'M'` is consistent across both sides.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-13b.s`
Companion `armv8.1-m.main` file tagged as `v8.1-M.mainline`. Integration role is testing promotion/compatibility to a newer M-profile architecture. Risk/study: explicit numeric arch tag distinguishes it.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-2a.s`
ARM EABI attribute bundle with many ABI tags (`20,21,23,24,25,26,28,30`) for `arm7tdmi`/softvfp. Integration role is one half of an ABI-attribute merge test. Study note: file name suggests comparison with `2b.s`.

## `sources/binutils-gdb/ld/testsuite/ld-arm/attr-merge-2b.s`
Companion ABI attribute bundle differing mainly in tag `28` and adding tag `18 = 4`. Integration role is checking merge conflict or selection among detailed ABI attributes. Risk/study: these numbered tags are best understood via ARM EABI docs, but visible differences are enough to track the test.
