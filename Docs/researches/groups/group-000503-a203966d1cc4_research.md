## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-no-shared-1.s`
PIC/MIPS non-shared multi-GOT stress input: macro `one_sym` emits thousands of global `sym_1_*` labels, each with `la` to itself, inside `func1` with `.cpload/.cprestore`. Depends on MIPS PIC GP setup; role is forcing large GOT allocation and self-reloc processing. Risk/study: symbol-count explosion and ABI-sensitive GP handling.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/multi-got-no-shared-2.s`
Companion multi-GOT generator for `func2`; same structure as file 1 but names `sym_2_*`. Integration is cross-object GOT pressure for non-shared links. Study the `.irp` expansion and local `la` relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt-lib.s`
Tiny N64 PIC library callee defining `bar` under `.abicalls`; body is just `jr $31`. Used as PLT target from another object. Risk is minimal; study the bare function metadata (`.frame/.mask/.fmask`) and N64 ABI call shape.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/n64-plt.s`
PIC0 caller defining `foo` that does `j bar`; meant to trigger N64 PLT/call relocation handling against the library object. Key config: `.abicalls`, `.option pic0`. Study direct jump-to-external behavior under PIC-disabled codegen.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/nan-2008.s`
Header-flag compatibility testcase selecting `.nan 2008` and adding one data byte so ELF flags matter. No symbol dependencies beyond section creation. Study linker merging/conflict rules for MIPS NaN mode flags.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/nan-legacy.s`
Legacy NaN counterpart to `nan-2008.s`; sets `.nan legacy` and forces a data section. Integration is flag-conflict testing when linked with other MIPS objects. Study ELF header flag propagation.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-n64.s`
N64 non-shared relocation testcase around linker-provided `__gnu_local_gp`: uses `%hi/%lo`, `%got`, and `%call16`, plus stores a data pointer. Depends on GP symbol synthesis by ld. Risk/study: mixed relocation classes for the same symbol in N64 mode.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/no-shared-1-o32.s`
O32 analogue of the previous file, using `addiu` and `lw`/`.4byte` instead of 64-bit forms. Role is verifying non-shared GOT/call16 treatment under o32. Study width-specific relocation encodings.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-micromips.s`
Mixed PIC/non-PIC microMIPS testcase: `f1` enters PIC mode then temporarily uses `.option pic0` to `jal f3`; `f2` is normal PIC; `f3` switches to non-microMIPS. Integration is linker stub/ISA-mode bridging. Risk: mode changes and call target encoding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a-r6.s`
MIPSr6 mixed PIC/non-PIC caller/callee set. `f1` does PIC-to-nonPIC `jal f3`; `f3` uses plain arithmetic instead of PIC prologue. Study r6 call handling and lack of delay-slot style differences.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1a.s`
Classic MIPS16 mixed PIC testcase: `f1` calls `f3` from a PIC function while `f3` is `.set mips16` and computes `_gp_disp`. Integration role is ISA/PIC interworking. Risk: MIPS16 call stubs and GP setup correctness.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1b-micromips.s`
Non-PIC entrypoint calling `f1/f2/f3` in microMIPS mode. Depends on functions from the matching `1a` object. Role is exposing how ld fixes mixed PIC/microMIPS call sites. Study emitted call veneers.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-1b.s`
Non-PIC entrypoint for the non-microMIPS `1a` testcase. It simply `jal`s the three functions to exercise linker interworking. Risk/study: call relocation rewriting across PIC/non-PIC and ISA boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-2a.s`
Minimal non-PIC starter calling external `foo`. Used with a versioned provider object to test symbol-version-aware call relocation. Study how `jal foo` binds when only `foo@@V2` is provided indirectly.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-2b.s`
Defines `foo2` and exports it as default-version `foo@@V2` via `.symver`; body returns immediately. Integration role is versioned symbol provider for `2a`. Risk/study: symbol aliases and default-version resolution.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a-r6.s`
R6 PIC functions `foo` and `bar`: `foo` self-loads through `%call16(foo)` and loads `data`; `bar` calls external `ext`. Depends on companion starter and data relocation handling. Study `%call16/%got` sequencing with `jrc`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a.s`
Mixed nomips16/mips16 PIC testcase: `foo` is regular PIC and self-calls via `%call16(foo)`; `bar` is MIPS16 and calls external `ext` after computing `_gp_disp`. Role is interworking plus local-data GOT use. Risk: MIPS16 GP bootstrap.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3b.s`
Non-PIC starter with local function `ext`; calls `foo`, then `ext`, and from `ext` builds GP via `__gnu_local_gp`, accesses local data, and tail-calls `bar`. Depends on `3a`. Study linker mediation between local non-PIC and PIC callees.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-4a.s`
Defines three data objects `obj1/obj2/obj3` with explicit `.type`/`.size` under `.option pic0`. Role is pure object-provider input. Study how object symbols and sizes drive relocation/output checks.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-4b.s`
Consumer of `obj1/obj2/obj3`: code materializes `obj1` with `%hi/%lo`; inline/data words reference `obj2/obj3`. Integration role is testing absolute relocations against external objects in non-PIC code/data. Risk: text and data reloc mixing.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-5a.s`
Non-PIC starter that takes absolute addresses of functions `foo/bar` and objects `obj1/obj2` in both text and data. Depends on external definitions. Study linker rules for function-vs-object absolute references.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-5b.s`
Defines function `ext` containing embedded words for `foo/bar/obj1/obj2`; mostly a relocation carrier. Integration is companion/provider object for absolute relocation classification. Risk: code section containing data words.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n32a.s`
n32 provider object exporting five trivial functions and four sized data objects `extd1..extd4`. Used as the “external” side of a larger PIC/non-PIC testcase. Study symbol sizes and ABI-wide pointer widths.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n32b.s`
n32 mixed-mode object: `f1` uses `.option pic0` call to local `f3`; `f2` builds GP from `%gp_rel(f2)` and accesses external funcs/data with `%call16`/`%got_disp`; data section references external objects. Role is dense relocation coverage. Risk: GP reconstruction math.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n32c.s`
n32 non-PIC starter calling `f1`, external functions, and materializing `f2/extd2/extd3` addresses plus data references. Depends on `6-n32a/b`. Study final relocation choices across internal/external text/data.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n64a.s`
n64 version of the external provider set from `6-n32a`; same symbols and object sizes, but paired with 64-bit consumers. Role is ABI-width coverage. Study how identical sources feed different relocation encodings.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n64b.s`
n64 analogue of `6-n32b`, using `ld` for `%call16/%got_disp` loads. Integration is PIC/non-PIC relocation coverage in 64-bit ABI. Risk: 64-bit GP-relative addressing and delay-slot ordering.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-n64c.s`
n64 starter equivalent to `6-n32c`; calls local and external code, materializes text/data addresses, and places external data refs in `.data`. Study ABI64 relocation output and call stub behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-o32a.s`
o32 external-provider set for five functions and four objects. Pure symbol source for the `6-o32*` tests. Study object sizes plus common o32 ABI function metadata.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-o32b.s`
o32 mixed object: `f1` does a non-PIC call to `f3`; `f2` uses `.cpload` and `%call16/%got` accesses to external funcs/data; local data also points at external objects. Role is o32 PIC/non-PIC relocation stress. Risk: GOT vs GOT_DISP differences from n32/n64.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-6-o32c.s`
o32 non-PIC starter analogous to the n32/n64 variants. Depends on `f1/f2` plus external `extf3..5` and `extd2/extd3`. Study how the same scenario differs under o32 relocation classes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-5.s`
PIC/TLS relocation sample using `%hi/%lo` on local label and `bar`, plus `%tprel_hi/%tprel_lo` for `local_tls` and `global_tls` in `.tbss`. Role is checking PIC-compatible relocation emission. Risk: local vs global TLS local-exec encoding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-6.s`
Variant using `li` and `lw` with `%tprel_*` instead of `lui/addiu`; exercises alternate assembler expansion and relocation pairing. Depends on TLS symbols in `.tbss`. Study emitted reloc forms after macro expansion.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-7.s`
Minimal `%highest/%higher` relocation testcase against a local label and `bar`. No data or external setup beyond undefined `bar`. Role is checking high-part reloc behavior under PIC contexts.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-j.s`
Two `j bar` instructions plus forced zero padding for objdump readability. Role is branch relocation/display testing. Risk/study: duplicate jump relocations and non-delay-slot zero bytes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-reloc-lui.s`
Two repeated `%hi/%lo(bar)` address materializations with padded zeros afterward. Used to observe relocation/disassembly output. Study repeated identical reloc pairs.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pie.s`
Minimal MIPS PIE-compatible start symbol using `.abicalls` and `jr $31`. Integration role is a baseline executable input for PIE tests. Risk is low; study default linker-generated PIE metadata.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr19977-r.s`
Single `.tdata` allocation of 28672 bytes. Pure TLS-size stress input, likely used to force boundary conditions. Study large TLS section sizing.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21334.s`
PIC function `foo` does `.cpload`, then `lwl $2,%got(bar)($28)` with weak hidden `bar`; padding added for objdump. Role is reproducing a GOT+unaligned-load bug. Risk/study: partial-word load on GOT entry for weak hidden symbol.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21375-mips16.s`
MIPS16 visibility/weak-symbol testcase with optional `prot/hidn/intr` visibility, two text sections `foo` and `bar`, and `%got/%call16` accesses to weak `fun/obj`. Integration role is linker relaxation/visibility correctness. Risk: MIPS16 access forms and visibility-driven local binding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21375-n32.s`
n32 counterpart using `%got_page/%got_disp/%got_ofst` on weak `obj` with optional visibility. `foo` uses normal loads; `bar` uses `lwl/lwr` variants. Study GOT-page relocation behavior and visibility-localization in n32.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21375-n64.s`
n64 version of the previous testcase using `ld/ldl/ldr` and `daddiu`. Role is 64-bit verification of GOT-page relocations for weak object references. Risk: partial 64-bit loads and page/ofst pair handling.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21375-xgot.s`
XGOT-specific weak `fun/obj` testcase using `%got_hi/%got_lo` and `%call_hi/%call_lo` sequences; `bar` uses `lwl/lwr` forms. Integration is large-GOT relocation correctness under visibility changes. Study split high/low GOT relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr21375.s`
Baseline weak `fun/obj` testcase using `%call16/%got`; `foo` uses `lw`, `bar` uses `lwl/lwr`. Role is classic PR21375 reproducer for visibility-sensitive relocation/localization. Risk: mixed aligned/unaligned loads on call/data GOT entries.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pr33793.s`
Defines trivial `__tls_get_addr` and a PIC `__start` performing `%tlsgd(var)` call via `%call16(__tls_get_addr)` plus explicit `.reloc ... R_MIPS_JALR`. Role is TLS GD relocation and JALR annotation testing. Study weak hidden TLS symbol handling and `.cprestore`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reginfo-1.s`
Simple object `foo` in custom section `.foo`, filled with 16 incrementing bytes via `.rept`. Likely used to compare reginfo/section metadata behavior with differing contents. Study only size/content sensitivity.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reginfo-2.s`
Same as `reginfo-1.s` but 32 bytes instead of 16. Role is paired size variant for reginfo or section-merging checks. No external dependencies.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/region1a.s`
Defines `foo` in `.text` as raw `.4byte 1`. Integration role is producer object whose symbol is referenced from another region testcase. Study absolute symbol placement across sections.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/region1b.s`
Defines a `.data` word pointing at external `foo`. Used with `region1a.s` to test data relocation across linker regions. Risk/study: region script placement and cross-section references.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/rel32.s`
Local-label self-reference testcase: `.word .Lfoo` surrounded by padding. Pure 32-bit relocation emitter for local symbol resolution. Study whether the linker preserves/localizes REL32-style references.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/rel64.s`
64-bit form of `rel32.s`, using `.dword .Lfoo`. Role is width-variant local relocation coverage. Study 64-bit addend encoding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/relax-jalr.s`
Contains multiple `jal __start` / `jal .Lstart` calls separated by padding. Used to test relaxation/jalr transformations and objdump output spacing. Risk: distance-sensitive relaxation outcomes.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-1a.s`
Dense relocation matrix around `_start/tstarta/t32a`, `%hi/%lo`, `%got`, `%gp_rel`, and `jal` with boundary addends; `.org 0xfff0` forces address-sensitive edges. Role is gold-standard source for expected relocation values. Study 0x7ff0/0x8010 carry boundaries carefully.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-1b.s`
Annotated expected-address companion to `reloc-1a.s`; same instruction pattern but comments spell target addresses after linking. Integration role is oracle-like input for relocation value validation. Study comments rather than behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-2a.s`
Like `reloc-1a.s` but omits `%got` cases, focusing on `%hi/%lo`, `%gp_rel`, and `jal`. Role is narrower relocation-boundary testcase. Study addend carry behavior without GOT indirection.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-2b.s`
Expected-value companion to `reloc-2a.s` with commented final addresses. Used to verify linker relocation math near 0x8000/0x10000 boundaries. Risk is purely arithmetic correctness.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-4.s`
Single floating-point immediate `li.d` in text plus oversized `.sdata`; likely tests small-data/GP overflow interactions with FP constant relocations. Depends on assembler pseudo expansion. Study section size side effects.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-5.s`
Loads `%gp_rel(i)` from `.sbss` after forcing `.sdata` to 64K. Purpose is GP-relative range/overflow testing. Risk/study: SDA window limits and sbss placement.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-6a.s`
Three `%got_page/%got_ofst` sequences for symbols `us/gs/ls`, with `us` and `gs` global and `ls` local. Role is testing page/ofst relocation behavior for symbols of different binding. Study malformed-looking `.globl us .text` syntax as intentional testcase input.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-6b.s`
Consumer counterpart referencing `us`, local/global text symbols `gs/ls`, and defining `_start`. Role is cross-object symbol-binding variant for `%got_page/%got_ofst`. Study how binding/classification changes relocation resolution.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-estimate-1a.s`
Defines custom alloc section `.foo` and a `.data` word referencing symbol `foo`; with `.abicalls` this is for relocation-estimation against a versioned/data symbol provider. Study interaction between odd section names and symbol references.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-estimate-1b.s`
Provides versioned object symbol `foo@@V2` via alias `foo2` in `.data`. Companion to `1a` for relocation-estimation/version-resolution behavior. Risk: object symbol versioning rather than function versioning.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-local-overflow.s`
Pathological local branch/jump reference: text `j init`, but `init` lives in `.data`. Purpose is provoking relocation/local-overflow diagnostics. Study cross-section control-transfer invalidity.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-merge-lo16.s`
Builds huge mergeable string section, defines `g`, then emits paired `%hi/%lo(g)` references where two `addiu` use the same LO16. Role is testing LO16 relocation merging and carry handling in merged sections. Risk: very large merge section offsets.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/reloc-pcrel-r6.s`
MIPSr6 PC-relative test using `auipc` + `%pcrel_lo(x+(2b-1b))` for four globals. Role is verifying label-delta-based low-part relocation resolution. Study matching of each `1:/2:` pair.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/sections.s`
Creates one word in many MIPS-special section names (`.got`, `.lit4`, `.mdebug.*`, etc.). Pure section-layout/classification input. Study reserved-section ordering and output-section mapping.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/start.s`
Declares many canonical entry aliases (`start`, `_start`, `__start`, `main`, `_main`) at one location, ending with `.dc.a 0`. Role is generic entry-symbol provider. Study how linkers choose defaults among common names.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/stub-dynsym-1.s`
Macro-generated exported symbol storm from `base_syms` to `dynsym`, then one `%call16(foo)` load. Purpose is stressing dynsym/stub sizing with many exported symbols. Depends on preprocessor-time values `dynsym/base_syms`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/stub-dynsym-2.s`
Tiny companion object with `%call16(foo)` and `%call16(bar)` loads. Used with file 1 to test stub/dynsym interactions for multiple callees. Study GOT/call entry allocation under symbol-table pressure.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/textrel-1.s`
Minimal function `foo` with CFI directives interleaved with `nop`s. Role is likely textrel/debug-frame handling testcase, not functional code. Study emitted unwind info from sparse instructions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden2a.s`
Text references hidden TLS symbol via `%gottprel(tls_hidden)`; defines large `.tdata` region and marks `tls_hidden` hidden/global. Role is IE-model hidden-TLS test with offset pressure. Study GOTTPREL handling when symbol is localizable.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden2b.s`
Consumer-only companion doing `%gottprel(tls_hidden)` with no definition. Used to compare same reference when definition is in another object. Risk/study: local vs external hidden TLS binding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden3a.s`
Generates four `%gottprel(foo@)` loads without defining the symbols, then large `.tdata` fill. Role is multi-entry GOT/TLS pressure input. Study repeated anonymous-symbol macro expansion.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden3b.s`
Defines the `foo@` TLS objects corresponding to file 3a, each with a `%gottprel` text reference, plus one undefined data word. Integration role is hidden-TLS resolution across many entries. Risk: text/data and TLS/undefined mixing.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4a.s`
Like `3a` but also emits 0x3000 `%got(undefa@)` loads to heavily consume GOT space. Purpose is stressing hidden TLS entries under large GOT pressure. Study interaction between ordinary GOT and TLS GOT slots.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-hidden4b.s`
Companion to `4a`: defines the TLS `foo@` symbols and also emits 0x3000 `%got(undefb@)` loads, plus undefined data ref. Role is cross-object large-GOT + hidden TLS testcase. Risk: multi-GOT spill behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-multi-got-1-1.s`
Massive symbol generator plus TLS references using `%tlsgd`, `%tlsldm`, and `%gottprel`; also defines `tlsvar_gd`, hidden `tlsvar_ld`, and `tlsvar_ie`. Purpose is multi-GOT TLS stress. Study co-existence of GD/LD/IE models in one huge object.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tls-multi-got-1-2.s`
Second half of the multi-GOT TLS pair: same huge symbol generation and TLS reference block, but no TLS definitions. Integration role is making TLS references span multiple large-GOT objects. Risk: duplicated access patterns across objects.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tlsbin-o32.s`
Comprehensive o32 executable-style TLS sample covering GD, LD, IE, and LE models, with inline dummy `__tls_get_addr` and real TLS variables in `.tbss/.tdata`. Role is baseline for linker TLS relaxation/reloc checks. Study each model’s instruction sequence.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tlsdyn-o32-2.s`
Secondary function `other` using both `tlsbin_*` and external `tlsvar_*` symbols across GD/LD/IE/LE models. Depends on `tlsdyn-o32.s` and another provider. Role is dynamic-link style cross-module TLS reference coverage. Risk: multiple module-local vs external TLS symbols in one function.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tlsdyn-o32.s`
Primary dynamic TLS executable sample, similar to `tlsbin-o32.s` but names symbols `tlsbin_*` and defines them locally. Integration role is provider/base object for `tlsdyn-o32-2.s`. Study relaxation opportunities from dynamic to local models.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/tlslib-o32.s`
Shared-library style TLS function `fn`: exercises GD, LD, and IE, but not LE, and defines local TLS vars. Role is library-side TLS relocation sample. Study which models remain valid in shared objects.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-branch.s`
Dense branch-alignment testcase: `b`, `beqzc`, and `bc` target labels `bar0..bar4`, presumably at differing alignments elsewhere. Purpose is detecting linker handling of unaligned branch targets/relaxation. Risk: ISA-specific alignment constraints.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-data.s`
Recursive macro emits 16 one-byte object symbols `bar@` in `.data` after aligned padding. Role is producer of deliberately unaligned data symbols. Study how relocation consumers behave for byte-aligned objects.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-insn.s`
Recursive macro emits eight tiny function symbols each containing `.insn` plus `.hword 0`, making odd instruction boundaries in `.text`. Purpose is unaligned instruction-symbol target testing. Risk: symbol-at-halfword boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-0.s`
Calls `bar0` and `bar2` with `jal`; padded for objdump. Used to test `jalx`/alignment conversions for targets with acceptable alignment. Study architecture mode-switch behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-1.s`
Single `jal bar1` variant targeting a differently aligned symbol. Role is negative/alternate alignment case for jalx logic. Risk: linker diagnostics vs stub insertion.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-2.s`
`bal` analogue of `unaligned-jalx-0.s`; tests branch-and-link rather than `jal`. Study whether relaxation/diagnostics differ for BAL encoding.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-3.s`
Single `bal bar1` alignment variant. Purpose is the corresponding edge case for BAL. Study branch-mode switching restrictions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-0.s`
`jal` to `bar0+4`, `bar1-2`, `bar2-4`, `bar3+2`; intended-valid/interesting addends around alignment. Role is addend-sensitive branch target testing. Study which offsets preserve alignment semantics.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-1.s`
Broader matrix of likely-illegal `jal` addends (+1/+2/+3/-1/-2/-3 etc.). Purpose is linker diagnostics for misaligned call targets. Risk is intentional invalidity.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-2.s`
BAL version of the “mostly valid” addend matrix from file 0. Integration role is ensuring BAL follows same addend/alignment rules as JAL. Study emitted relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-jalx-addend-3.s`
BAL version of the invalid addend matrix. Purpose is negative testing for BAL misalignment diagnostics. No extra dependencies.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-ldpc-0.s`
Tests `ldpc` to presumably aligned `bar0` and `bar8`. Role is PC-relative load alignment coverage. Study alignment granularity expected by `ldpc`.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-ldpc-1.s`
Negative/alternate `ldpc` cases against `bar1/bar2/bar4`. Purpose is linker validation of PC-relative load target alignment. Risk is ISA-specific offset restrictions.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-lwpc-0.s`
`lwpc` aligned cases for `bar0/bar4`. Simple producer for PC-relative word-load relocation tests. Study range/alignment behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-lwpc-1.s`
Unaligned `lwpc` cases to `bar1/bar2`. Role is negative alignment testing for word PC-relative loads. Likely expects warnings or different reloc handling.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/unaligned-text.s`
Like `unaligned-data.s` but emits 16 one-byte object symbols in `.text`. Purpose is creating unaligned text-addressed object symbols for relocation consumers. Study symbol placement vs section alignment.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/undefined.s`
Self-documented bug reproducer: PIC function `foo` uses `%got_page(bar)` where `bar` is undefined; comments explain previous assertion failures in global GOT indexing. Role is regression coverage for undefined-symbol handling. Study comment narrative closely.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/undefweak-overflow.s`
Large matrix of branches, jumps, `lwpc/ldpc`, `gp_rel`, and microMIPS/mips16 transitions against undefined weak `foo`. Purpose is ensuring undefined weak references are not treated as overflow. Study architecture-mode-specific branch encodings.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks-forced-local-1.s`
VxWorks-specific call16/got testcase loading `foo1/foo2/foo3` and `bar`, then defining the local functions. Role is verifying forced-local treatment for some symbols under VxWorks semantics. Study which call16 refs stay local.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks1-lib.s`
VxWorks PIC-like library function `foo` using `__GOTT_BASE__/__GOTT_INDEX__`, modifying common `x`, calling local/global/external functions, and defining local/global data with function/data pointers. Role is comprehensive VxWorks GOT/PLT/textrel source. Risk: mixed code/data relocations.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks1-lib.td`
Expected-text dump fragment matching a `TEXTREL` entry. Not executable code; role is test oracle for linker output. Study only if validating emitted dynamic tags.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks1.s`
Executable-side VxWorks input calling `foo`, `sexternal`, and `sglobal`, and defining local/external data objects. Depends on the library object. Study PLT/textrel generation on the consumer side.

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/vxworks2.s`
Minimal VxWorks starter that just returns. Baseline/no-reloc input for comparison with richer VxWorks tests.

## `sources/binutils-gdb/ld/testsuite/ld-misc/dummy.s`
Empty placeholder object source. Role is likely ensuring the linker tolerates blank assembler inputs or empty archives. No symbols, no dependencies.

## `sources/binutils-gdb/ld/testsuite/ld-misc/foo.s`
Defines `foo` and `bar` at the same text location with one byte of content. Purpose is alias/same-address symbol behavior. Study symbol table ordering and duplicate-address names.

## `sources/binutils-gdb/ld/testsuite/ld-misc/just-symbols-0.s`
Creates global data symbol `foo` at offset `0x12` via `.org`. Role is a “just symbols” provider for another object. Study sparse section layout and symbol-only linking.

## `sources/binutils-gdb/ld/testsuite/ld-misc/just-symbols-1.s`
Data object defines `bar`, stores address of external `foo`, then `.org 0x10`. Companion consumer for just-symbols linking. Risk: relocation against symbol-only input.

## `sources/binutils-gdb/ld/testsuite/ld-misc/start.s`
Defines common entry aliases (`start/_start/__start/main`) and stores address of external `foo`. Generic linker-start testcase used across targets. Study entry-symbol precedence.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/a.s`
MMIX file defining global text symbol `a` with `SET $253,4`. Used as branch/jump target in other MMIX tests. Study basic MMIX symbol/export syntax.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/areg-256.s`
Defines global register symbol `areg` as `$255+1`, intentionally beyond normal range. Purpose is error/boundary testing for symbolic registers. Risk is invalid register allocation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/areg-t.s`
Defines text symbol `areg` as code (`SWYM 4,8,16`), contrasting with register-symbol variants. Role is type-conflict/input-ambiguity testing. Study how the linker distinguishes symbol kinds.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/aregm.s`
Defines register/global symbol `areg GREG Main+4` and uses it in `LDOU` forms, plus `Main+8`. Role is GREG relocation and expression handling. Depends on `Main` from companion input.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badfil1.s`
Raw binary-coded malformed MMO fragment containing two `LOP_FILE` records with the same file number. Purpose is negative parser coverage for MMIX binary input. Study only the byte protocol.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badfil2.s`
Malformed MMO fragment with a `LOP_FILE` for file 42 lacking a name after earlier reuse. Role is file-record validation testing. No code-level dependencies.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badfixo.s`
Malformed `LOP_FIXO` record with invalid YZ field. Purpose is MMO parser rejection. Study bytes/comments, not execution.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badloc.s`
Malformed `LOP_LOC` with invalid YZ field. Integration role is negative MMO input. Risk is purely parser-side.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badlop.s`
Contains invalid lopcode `0xff`. Used to ensure binary input validation catches unknown records.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badm2.s`
Malformed MMO ending sequence where `LOP_END` count does not match prior `LOP_STAB`. Purpose is end-record consistency checking. Study structured bytes.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badmain.s`
Binary MMO end fragment whose `:Main` value disagrees with start-address initialization. Role is Main-symbol validation. No source-level execution role.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badquot.s`
Malformed `LOP_QUOTE` with non-zero YZ field. Negative parser testcase for quoted data records.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badrx1.s`
Bad `LOP_FIXRX` with non-zero Y field plus operand word. Role is precise validation of fixup-record format.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badrx2.s`
Bad `LOP_FIXRX` with invalid Z field (neither 16 nor 24). Purpose is another parser rejection path.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-badrx3.s`
Bad `LOP_FIXRX` where operand’s first byte is invalid. Study as binary-format edge coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-bend.s`
Standalone invalid `LOP_END` not at file end and with wrong count. Purpose is ensuring strict end-marker placement.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-bstab1.s`
Invalid `LOP_STAB` with non-zero y/z. Simple malformed MMO input for diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-fixo2.s`
Valid-looking `LOP_FIXO` record storing current address at a huge 64-bit location. Role is exercising wide-address fixup handling in binary MMO ingestion.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-goodmain.s`
Good MMO end fragment providing a valid `:Main` symbol and end record. Used as positive companion to many malformed binary inputs. Study byte sequence as canonical terminator.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-loc64k.s`
MMO-start fragment with two instructions 64K apart and partial subsequent records. Purpose is large-address `LOP_LOC` handling. Risk: sparse address mapping in binary input.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-nosym.s`
Valid-ish end-of-MMO fragment with no symbols. Role is testing whether symbolless files are accepted.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-offloc.s`
Binary fragment with 64-bit `LOP_LOC` then 16 bytes of raw data. Used to test off-location insertion into MMO address space.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-offlocmis.s`
Like `b-offloc.s` but uses misaligned `LOP_LOC` addresses and a later `LOP_QUOTE`. Purpose is testing alignment normalization when importing misaligned MMO data. Study comments carefully.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-post1.s`
Binary `LOP_POST` initializing `$255` with 4, expecting later `LOP_STAB`. Positive base fragment for MMO composition tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-twoinsn.s`
Binary fragment encoding start of an MMO file with two instructions and no terminator. Common base input for many binary MMO tests. Study as minimal well-formed prefix.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-widec.s`
Valid MMO end fragment where the `n` in `:Main` is encoded as a wide char with zero high byte. Purpose is accepted-wide-char behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-widec2.s`
Same as previous but wide-char high byte is `0xff`, which should be rejected. Negative charset/parsing testcase.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/b-widec3.s`
Wide-char plus normal-char collision for symbol spelling, causing duplicate symbol naming. Role is collision-handling coverage in MMO symbol import.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-1.s`
Single MMIX instruction `LDA $42,x+42` requiring linker-supplied GREG/BPO handling. Purpose is base-pointer optimization relocation testing.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-10.s`
Huge repetition `223*4*8` of `LDA _start+i*64`, explicitly overflow-oriented. Role is exhausting BPO/GREG allocation limits.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-11.s`
222 repeated `LDA _start+i*256` forms. Boundary-nearby positive/negative size testcase for BPO allocation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-2.s`
Defines global `y` and uses `LDA $33,y+8`. Small BPO testcase with external symbol visibility.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-3.s`
`LDOU $121,_start+42+4+4+257` stresses expression folding in BPO-capable relocation. Study constant-addend handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-4.s`
223 `LDA` repetitions; likely boundary value before overflow relative to file 10. Purpose is sizing threshold verification.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-5.s`
Places symbol `x` in a custom section and performs `LDA $45,x+4200`. Tests BPO allocation when a real section symbol coexists with the relocation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-6.s`
Same idea as `bpo-5.s` but much larger addend `42000` and different section/symbol. Role is range-sensitive BPO behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-7.s`
`LDA $77,areg-5` where `areg` is expected to be a register symbol; comments say this should error. Purpose is invalid symbol-kind handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-8.s`
Mixes BPO-like `LDA $54,areg-8` with an ordinary `.quad areg-4`. Role is verifying coexistence of BPO and normal relocations in one section.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bpo-9.s`
`223*4` repeated `LDA` instructions, another scale boundary for GREG/BPO resource exhaustion. Study threshold progression across files 9/10/11.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec1.s`
MMIX `BSPEC 2` with `TETRA :Main+42`. Purpose is special-section handling carrying a `Main` relocation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec2.s`
`BSPEC 3` containing `TETRA ext1`. Role is external-symbol variant for special-section relocation handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec801.s`
`BSPEC 80` with single tetra `0x98000001`; likely crafted section-header metadata. Purpose is parser/section synthesis testing for special bspec 80.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec802.s`
Malformed `BSPEC 80` name payload that ends before a valid quoted continuation. Negative special-section parser testcase.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec803.s`
Another malformed `BSPEC 80`: section-name payload mixes quoted and non-quoted bytes into later fields. Purpose is strict record-format validation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec804.s`
Malformed `BSPEC 80` where section length high part is missing/ill-terminated after otherwise valid name/flags. Study comments for exact failure mode.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec805.s`
Variant of previous with explicit zero high-part but truncated later fields. Role is parser robustness on partially valid BSPEC 80 metadata.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec806.s`
Uses `OCTA 12` for section length but still truncates the following VMA-related data. Negative long-length-field coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec807.s`
BSPEC 80 ends after high VMA part only. Purpose is another truncated metadata case for special-section parser.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bspec808.s`
Provides indecent/oversized section length values in BSPEC 80. Role is sanity-check coverage for length bounds.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/bza.s`
Simple MMIX `BZ $234,a` surrounded by setup padding. Used as external-branch relocation testcase to symbol `a`.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/data-1.s`
Minimal `.data` with `OCTA #42`. Baseline data-section emission/input for MMIX tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/data1.s`
Places data at high `LOC #20 << 56`; symbol `xx` stores `Main+44`. Purpose is far-address data relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/dloc1.s`
High-address data section at `LOC ... + #200` with `dloc1` tetra values and global export. Used with `dloc2.s` for discontiguous data layout tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/dloc2.s`
Companion high-address data block defining `dloc2`. Role is multi-object placement at identical high locations.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/ext1-254.s`
Defines `ext1 IS 254`, यानी absolute symbol near register space boundary. Used in relocation/error tests distinguishing absolute constants.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/ext1.s`
Defines `ext1 IS 252`; basic absolute symbol provider for many MMIX tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/ext1g.s`
Defines `ext1 GREG`, making it a global register symbol. Used to test register-symbol resolution across objects.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/ext1l.s`
Defines `ext1` as a real text symbol with `SWYM`. Role is symbol-kind contrast to `IS`/`GREG` versions.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/getaa.s`
Simple `GETA $123,a` external-symbol relocation testcase with padding. Study GETA expansion/relocation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/greg-1.s`
Allocates one global GREG symbol `areg` with large constant. Baseline GREG provider for later symbolic-register consumers.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/greg-2.s`
Allocates another GREG symbol `b`. Used to test multiple global register allocations across files.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/greg-3.s`
Allocates GREG symbol `c` to immediate `#42`. Completes multi-GREG resource pool variants.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/greg-4.s`
Defines one local GREG `lsym`. Role is local-register allocation behavior rather than global export.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/greg-5.s`
Defines 16 local GREGs `A..P`. Purpose is bulk local register allocation and exhaustion coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/gregbza1.s`
Uses symbolic register `areg` in `BZ areg,a`; comment notes expansion ordering matters. Role is ensuring register-symbol reloc resolves before branch relocation expansion.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/gregget1.s`
`GETA areg,a` with symbolic register `areg`; same ordering concern as above, but for GETA expansion. Study combined register/symbol relocation ordering.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/gregget2.s`
Like previous but using register symbol `b`. Role is second-provider variant.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/gregldo1.s`
Three `LDO`/`LDOU` forms using `areg` in base or index position. Purpose is register-symbol substitution in memory operands.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/gregpsj1.s`
`PUSHJ areg,a` with symbolic register `areg`; tests expansion ordering for push/jump instructions using GREG symbols.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/jumpa.s`
Simple `JMP a` external branch testcase with padding. Baseline MMIX jump relocation input.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loc1.s`
Places symbol `loc1` at `LOC #1000` with one `SWYM`. Purpose is explicit-location text placement.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loc10.s`
Single `GETA $0,Boot` line, apparently testing default origin handling when `Boot` equals current location/special start symbol. Minimal but address-sensitive.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loc2.s`
Places `loc2` at `LOC #2000`. Companion to `loc1.s` for multi-location ordering.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loc8.s`
Defines `__.MMIX.start..text` absolute to `0x8000...` then `Boot GETA $0,Boot`. Purpose is linker recognition of section-start pseudo symbol.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loc9.s`
Sets location counter directly to `#8000...` and defines global `Boot`. Alternative high-address start testcase.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/local1.s`
Marks `ext1` local with `LOCAL ext1` then emits `SWYM`. Purpose is symbol-localization directive handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/local2.s`
Uses `LOCAL 128` then `SWYM`; likely numeric variant of LOCAL directive. Study acceptance and meaning of numeric locality limits.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/locdo.s`
`LOC Data_Segment+2` then `od OCTA od`; tests odd-aligned OCTA self-reference in data segment. Risk: misalignment correction.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/loct.s`
`LOC #1002`, `t SWYM`, then `TETRA t`; mixes unaligned text location and self-reference. Purpose is relocation at nonstandard code addresses.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/locto.s`
`LOC #1002` with `od OCTA od`; data self-reference at odd location. Role is misaligned octa relocation testing.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/main1.s`
Defines `Main` in `.text` with `SET $253,1`; baseline `Main` provider for MMO/Main-symbol tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/nop123.s`
Single explicit `SWYM 1,2,3` nop-like instruction for padding. Used where non-zero/non-default text bytes matter.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pad16.s`
Just 16 bytes of zero `.space` in `.text`. Padding helper for relocation-distance tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pad2p18m32.s`
Large `.text` padding of `(1<<19)/2 - 32`, documented for short-range reloc tests. Pure spacing utility.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pad2p26m32.s`
Huge padding `(1<<27)/2 - 32` for long-range reloc tests. Again, distance-control helper.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pad4.s`
Four-byte text padding utility.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pr12815-1.s`
Compiler-generated MMIX sample with mixed `.text/.data`, `foo` data symbol, and `main` manipulating memory via `LDT/STTU`. Role is reproducing PR12815 relocation/section issues. Study mmixal `LOC` comments and split-section flow.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pr12815-2.s`
Another compiler-generated sample whose `main` does two `PUSHJ $1,bar`. Used by PR12815/PR20125 with/without weak `bar`. Study call relocation on repeated unresolved targets.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pr20125.s`
Adds `.weak bar` then includes `pr12815-2.s`. Purpose is weak-reference variant of that regression. Study how include-based reuse changes only symbol binding.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/pushja.s`
Simple `PUSHJ $12,a` external-call testcase with padding. Baseline PUSHJ relocation input.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/regext1.s`
Defines `ext1 IS $252`, i.e. external symbol equal to a register number. Used to test symbol/register ambiguity resolution.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-1.s`
Creates four differently flagged/named sections with mixed `TETRA/BYTE/OCTA` content. Role is section-creation and naming/orphan-placement coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-10.s`
Two `.text.*` sections sized to be near merge/chunk boundaries with explicit bytes and spaces. Purpose is output-section joining/alignment edge cases.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-2.s`
Minimal custom executable section `.other` with three tetras. Companion input for section layout tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-6.s`
Defines `.debug_frame` with absolute references to `a` and to `debugb` itself. Role is debug-section relocation handling in MMIX.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-7a.s`
`.di` section of size 32765-ish with distinctive boundary bytes 42/43. Used with other `7*` variants to test section concatenation around 32K boundaries.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-7b.s`
Same `.di` boundary testcase, bytes 44/45 and one byte larger. Purpose is size-threshold variation.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-7c.s`
Further `.di` size variant with bytes 46/47. Study boundary-dependent section placement/compression.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-7d.s`
Another `.di` variant, bytes 48/49.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-7e.s`
Largest `.di` variant, bytes 50/51. The 7-series collectively probe 32K neighborhood behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-8a.s`
`.text.1` section with byte 42, 32759 spaces, then 43. Purpose is text-section size boundary coverage.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-8b.s`
Same as previous but 32764 spaces and bytes 44/45. Range/size variant.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-8d.s`
Another `.text.1` variant near boundary with bytes 48/49. Used with 8a/8b/8m to study merge/alignment cutoffs.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sec-8m.s`
Mid-sized `.text.1` sample with distinctive byte pattern embedded between zero blocks. Purpose is checking data integrity after section merging/placement.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/start.s`
Minimal MMIX `_start` symbol with `SET $253,1`. Generic entrypoint provider for many tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/start2.s`
Pads text with `SWYM 1` before defining `_start` at `SWYM 2`. Purpose is non-zero start offset testing.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/start3.s`
GC-related `.init` section whose `_start` references `x+41` and `x2+42`; comments explain whole-file section retention expectations. Study garbage-collection reachability rules.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/start4.s`
GC companion with kept `.init` section that references nothing. Purpose is proving unrelated sections in the same file can all be discarded.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/sym-2.s`
Declares 128 local labels `a1..a128` for symbol-table scalability in MMO, usually assembled with `-globalize-symbols`. Role is symbol-count stress. No code behavior.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-ae.s`
Defines empty `.tm_clone_table,"a"` and global `__TMC_END__`. Purpose is TM clone table section-flag handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-ape.s`
Same clone-table end symbol but section explicitly `@progbits`. Role is section-type variant.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-awne.s`
Clone-table section marked alloc+write, `@nobits`. Another flag/type combination for start/stop symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-awpe.s`
Clone-table section alloc+write, `@progbits`. Completes matrix of section attributes.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-d-ap.s`
Populates `.tm_clone_table,"a",@progbits` with four tetras. Role is non-empty table variant for section placement/content tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-d-awp.s`
Writable populated clone-table variant. Study how flags change output mapping.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-d.s`
Default-attribute populated clone-table. Baseline against explicit-attribute variants.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-e.s`
Default-attribute empty clone-table end symbol. Another baseline for orphan/section merging tests.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/tm-orph1.s`
Text uses `LDA $252,__TMC_END__+7`. Purpose is testing generated end symbol for orphan `.tm_clone_table` placement.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/undef-1.s`
Uses undefined register-like symbol `regvar` in `ADDU regvar,$8,$9`. Purpose is undefined-symbol diagnostics where symbol appears in register position.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/undef-2.s`
`PUSHJ $5,undefd` with undefined target. Baseline undefined function relocation testcase.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/wrap1a.s`
Calls `deal` via `pushj $0,deal`. Used with wrap support objects to test `--wrap=deal`.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/wrap1b.s`
Defines `__wrap_deal` that jumps to `__real_deal`. Role is wrapper implementation for `wrap1a/1c`.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/wrap1c.s`
Defines real `deal` as `swym 0`. Provider side of wrap testcase.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/wrap3a.s`
Calls `__wrap_deal` directly. Used to test wrap logic when caller already names the wrapper.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/wrap3b.s`
Defines `__wrap_deal` but jumps to plain `deal` instead of `__real_deal`. Purpose is alternative wrap-resolution path.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/x.s`
Main file for linkonce/EH testcase: `_start` references weak linkonce `fn/fn2`; `fn` is in `.gnu.linkonce.t.fn`; `.gcc_except_table` references local labels inside `fn`. Role is ensuring kept/discarded linkonce functions update exception-like tables correctly. Study local-label relocations into discarded COMDATs.

## `sources/binutils-gdb/ld/testsuite/ld-mmix/y.s`
Library-side linkonce providers for `fn2` and alternate `fn`, plus `.gcc_except_table` entries that should zero when section is discarded. Companion to `x.s`. Risk/study: relocations into discarded linkonce sections.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i112045-1.s`
MN10300 text testcase with `add` using expressions `0x1000-L01`, `L01+0x123`, and `L02-L01`. Purpose is linker expression/relaxation correctness in instruction immediates.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i112045-2.s`
Data-side label-difference testcase with `L04-L0x` and absolute `.equ L00,0xff`. Role is relocation arithmetic in data.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i112045-3.s`
Text `mov L001,A0` repeated, with `.rodata` storing `L003-L001` and `L003-L002`. Purpose is cross-section label-difference correctness.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i126256-1.c`
Simple C caller `sub0` that invokes external `sub(i)`. Used with file 2 to test ordinary inter-object call linking on MN10300.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i126256-2.c`
Defines `sub` returning `i+10`. Companion provider for previous file; no special linker trick beyond function resolution.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i127740.s`
Function `_main` loads `_g_label`, with `_dummy` aligned far away and self-referential data. Comment says instruction is changed by relaxations. Role is relaxer correctness around aligned padding and symbol references.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i135409-1.s`
Several functions use `mov L001,A1` before and after labels, with `.size` ranges and later `.data` label `L001`. Purpose is PR135409 line/range/relaxation correctness when function extents and reloc sites shift.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i135409-2.s`
Similar relocation/label-range testcase with `_func`, multiple local labels `_A/_B/_C/_D/BOTTOM`, and alignments. Study how relaxation affects symbol positions inside sized functions.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i135409-3.s`
Single function where `BOTTOM` is inside function body before `.balign`; another PR135409 range-edge case. Risk: function size vs alignment padding.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i135409-4.s`
`_start` jumps to `L001` in `.text1`. Purpose is cross-section branch relocation to secondary text section.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i135409-5.s`
Same as previous with slightly different spacing/indentation; likely assembler syntax robustness or duplicate coverage for the same PR.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i143317.s`
Merged-string-section testcase: `.rodata.str1.1` contains several strings, text does `GOTOFF` loads to `L001` and `L004`, then more mergeable strings including a duplicate `"hogehoge"`. Purpose is merge-section relocation adjustment. Study string folding side effects.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i36434-2.s`
Text function loads `.LC1` and `.LC2`; `.LC1` is a 32K-long mergeable string to force large offset behavior. Purpose is relocation/range handling for big merge-string sections.

## `sources/binutils-gdb/ld/testsuite/ld-mn10300/i36434.s`
Smaller variant loading `.LC2` from a one-character mergeable string. Baseline for the large-string case.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/attr-gnu-main.s`
Minimal MSP430 `main` infinite loop. Likely used to attach/check GNU attributes from a normal function-bearing object. No external deps.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/attr-gnu-obj.s`
Just a common symbol `a`. Purpose is object-only input for GNU-attribute merge/placement tests.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/initarray.s`
Defines `.preinit_array`, `.init_array`, `.fini_array` entries and a `main` that loads their start symbols and calls them. Role is validating linker synthesis/order of array start symbols on MSP430. Risk: calling raw section contents as function pointers.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-data-bss-unique-sec.s`
Compiler-generated MSP430 program with variables split into unique `.data.glob_var_array` and `.bss.glob_bss_array` sections, and `main` iterating over them. Role is testing unique-section lowering/mapping. Study transformed section names and array accesses.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-data-bss.s`
Same program but with standard `.data` and `.comm` BSS. Baseline against unique-section variant.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-text-rodata-unique-sec.s`
Program with constant array in unique `.rodata.glob_const_array` and function in `.text.main`. Used to verify section name transformation and placement for text/rodata unique sections.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/main-with-text-rodata.s`
Baseline non-unique-section version of previous source. Study only standard `.rodata`/`.text` mapping.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/reloc-lo-430x.s`
Tests MSP430X `lo(P)` relocation in `foo`, then `main` calls `foo` and loops; BSS defines global `P`. Purpose is low-part relocation correctness for 20-bit address model.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/uleb128.s`
Data layout with symbols `bar/foo/foo2`, then text emits `.word` diffs and `.uleb128` diffs requiring 1-byte vs 2-byte encodings. Role is variable-length relocation/output-size handling. Study symbol distance encoding.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/upper-input-sections.s`
Places code/data/bss/rodata into `.upper.*` sections and uses them from `main`. Purpose is linker-script mapping for upper memory regions. Study section naming and symbol references.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/valid-map-foo.s`
Function `foo1` in unique `.text.foo1` with map-file-oriented comments. Used with `valid-map.s` and expected map to ensure transformed section names appear correctly.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/valid-map.map`
Expected map snippet requiring `.lower.text.foo1`. Not source code; test oracle for section-name transformation.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/valid-map.s`
Defines data `a`, helper `foo`, and `main` calling `foo`; compiler output used with map validation. Study how section names from `valid-map-foo.s` appear after lowering.

## `sources/binutils-gdb/ld/testsuite/ld-msp430-elf/warn-no-lower.s`
Program with `.rodata` string pointer stored in `.data` object `foo`, then `main` mutates `foo`. Role is likely warning coverage when sections cannot be lowered to lower memory. Risk/study: addressability constraints for rodata/data.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/branch.s`
NDS32 branch-relaxation input: `_start` uses many conditional branches to `main` in `.text.2`. Role is ensuring linker can resolve/relax branch encodings across sections.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/diff.s`
Defines code labels `.L0/.L1`, then data `WORD/HALF/BYTE/ULEB128` storing their difference. Purpose is relocation-width and ULEB128 delta correctness.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/gp.s`
Data symbol `mydata` and text using many `*.gp` addressing forms to it. Role is GP-relative relocation and instruction relaxation coverage. Study all load/store opcode variants.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/imm.s`
Uses `la $r0, imm32/imm20/imm5`; companion file defines those absolute symbols. Purpose is immediate-relaxation based on constant width.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/imm_symbol.s`
Defines absolute symbols `imm32`, `imm20`, `imm5` via `.set`. Provider for immediate-size tests.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/relax_jmp.s`
Simple `j main` and `jal main` to function in `.text.2`. Role is jump/call relaxation across sections.

## `sources/binutils-gdb/ld/testsuite/ld-nds32/relax_load_store.s`
Data objects `myword/myshort/mybyte` and corresponding loads in text. Purpose is load/store relocation relaxation based on object size/range.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/gotha1.s`
OpenRISC GOTHA/PLT testcase: computes GOT base with `gotpchi/gotpclo`, loads object `x` through `gotha/got`, then calls `func` via `plt(func)`. Depends on `x` and `func` from `pltlib.s`. Study split GOT high-address sequences.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/gotha2.s`
Function `test` computes GOT base and loads address of `i` via `gotha/got`. Role is object-address, not PLT-call, coverage for GOTHA relocations.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/offsets1.s`
Defines large `x` then 100 repeated `movhi ha(x+i)` / `sw lo(x+i)` stores. Purpose is many `ha/lo` offset relocations over increasing addends. Study carry behavior.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/plt1.s`
Two direct jumps via `plt(x)` and `plt(y)`. Depends on exported data/function names in `pltlib.s`; used to inspect PLT entry generation.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/plta1.s`
Like `plt1.s` but uses `plta(x/y)` relocation form. Purpose is alternate PLT-address relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-or1k/pltlib.s`
Defines data symbols `x/y` and trivial function `func`. Provider object for OR1K GOT/PLT tests. Study symbol-type diversity in one library-like object.

## `sources/binutils-gdb/ld/testsuite/ld-pdp11/sections.s`
Classic PDP-11 section test: `_start` moves `_data` to `_bss`, then defines `_data` and `_bss` in their respective sections. Role is ensuring basic `.text/.data/.bss` symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aarch64a.s`
Large PE/COFF AArch64 relocation matrix covering absolute 32/64-bit refs, RVAs, branches, `adrp/adr`, page-offset loads/stores, and add-lo12 against `foo/bar`. Purpose is broad relocation-encoding coverage. Study each relocation family and addend legality.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aarch64b.s`
Companion defining `bar` at a known offset with one preceding `.long` and one `.dword`. Provider side for the previous relocation matrix.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aligncomm-1.c`
PE test with vector-aligned common `r` and `.drectve` directives `-aligncomm:_r,4` and `-aligncomm:r,4`; `main` returns low address bits of `raddr`. Purpose is checking forced common alignment via directives.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aligncomm-2.c`
Same as file 1 but with extra globals `s1/s2`, altering layout pressure. Role is alignment persistence amid more preceding data.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aligncomm-3.c`
Adds `s3`; another layout-pressure variant for `aligncomm`. Study whether alignment survives growing data set.

## `sources/binutils-gdb/ld/testsuite/ld-pe/aligncomm-4.c`
Adds `s4`; largest layout-pressure variant. Purpose remains directive-driven common alignment.

## `sources/binutils-gdb/ld/testsuite/ld-pe/basefile1.s`
Defines PE entry aliases and data symbols `_d1/_d2/_d3`, with `_d2` using `.secrel32 _d3`. Role is base-file/secrel relocation coverage in PE.

## `sources/binutils-gdb/ld/testsuite/ld-pe/cfia.s`
Defines entry symbols plus a discardable `.text$abc` COMDAT with CFI in `.debug_frame`. Purpose is PE CFI/debug-frame handling when one object also contains the real entrypoint.

## `sources/binutils-gdb/ld/testsuite/ld-pe/cfib.s`
Contains only the COMDAT `.text$abc` and matching `.debug_frame` CFI. Companion to `cfia.s` for COMDAT dedup/debug handling.

## `sources/binutils-gdb/ld/testsuite/ld-pe/direct2_client.c`
Executable that calls three differently-decorated import paths (`cdecl/stdcall/fastcall`) through library-layer trampolines and checks that outputs were written. Role is import library and calling-convention decoration correctness.

## `sources/binutils-gdb/ld/testsuite/ld-pe/direct2_dll.c`
DLL exports three functions with different Windows calling conventions, each storing `junk1` into `*junk2`. Provider side of the direct-import test.

## `sources/binutils-gdb/ld/testsuite/ld-pe/direct2_dll.def`
DEF file exporting the three DLL functions. Role is explicit export-name control for the previous C DLL.

## `sources/binutils-gdb/ld/testsuite/ld-pe/direct_client.c`
Simple dllimport client calling `dll_func`. Baseline direct import testcase.

## `sources/binutils-gdb/ld/testsuite/ld-pe/direct_dll.c`
Simple dllexport provider returning 10 from `dll_func`. Companion to `direct_client.c`.

## `sources/binutils-gdb/ld/testsuite/ld-pe/exclude-symbols-def-i386.s`
Defines `_sym1.._sym5` all at one `ret`. Used with DEF-based exclusion rules on i386. Study name decoration (`_sym` vs `sym`).

## `sources/binutils-gdb/ld/testsuite/ld-pe/exclude-symbols-def-x86_64.s`
Same symbol set without leading underscores for x86_64 PE. Companion architecture variant.

## `sources/binutils-gdb/ld/testsuite/ld-pe/exclude-symbols-def.def`
DEF file naming DLL and `EXCLUDE_SYMBOLS sym2 sym4`. Test oracle for export suppression.

## `sources/binutils-gdb/ld/testsuite/ld-pe/exclude-symbols-embedded-i386.s`
Same symbol set as i386 DEF test, but exclusion directives are embedded in `.drectve`. Purpose is directive-based export suppression.

## `sources/binutils-gdb/ld/testsuite/ld-pe/exclude-symbols-embedded-x86_64.s`
x86_64 embedded-directive counterpart. Study directive parsing without leading underscore.

## `sources/binutils-gdb/ld/testsuite/ld-pe/export_dynamic_warning.s`
Minimal `_start` with `nop`; likely used only to provoke/inspect `--export-dynamic` warnings on PE. No real behavior.

## `sources/binutils-gdb/ld/testsuite/ld-pe/exports.s`
Intentionally empty source. Placeholder for export-table tests where exports come entirely from scripts/defs.

## `sources/binutils-gdb/ld/testsuite/ld-pe/image-fixup-16.s`
Data word `foo` followed by 16-bit self-reference. Purpose is PE image-base fixup generation for 16-bit relocation records.

## `sources/binutils-gdb/ld/testsuite/ld-pe/image-fixup-32.s`
32-bit self-reference counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-pe/image-fixup-64.s`
64-bit self-reference counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-pe/image_size.s`
Defines text `_start` and data `data`, one byte each. Purpose is checking computed PE image/data/text sizes.

## `sources/binutils-gdb/ld/testsuite/ld-pe/longsecn.s`
Creates many long and `$`-suffixed section names across text/data/rodata. Role is PE long-section-name encoding and grouping coverage.

## `sources/binutils-gdb/ld/testsuite/ld-pe/non-c-lang-syms.s`
Defines `main/_main` plus many `.comm` symbols with dots, dollars, trailing punctuation. Purpose is symbol-name legality/export handling for non-C naming patterns.

## `sources/binutils-gdb/ld/testsuite/ld-pe/orphana.s`
Defines entry symbols then orphan `.foo,"b"` BSS section. Purpose is orphan-section placement in presence of standard entrypoint.

## `sources/binutils-gdb/ld/testsuite/ld-pe/orphana_nu.s`
Same orphan-BSS test but with undecorated startup aliases too (`mainCRTStartup`, `start`). Role is startup-name variant.

## `sources/binutils-gdb/ld/testsuite/ld-pe/orphanb.s`
Standalone `.foo` with four longs. Producer for orphan section placement tests.

## `sources/binutils-gdb/ld/testsuite/ld-pe/orphand.s`
Standalone `.foo,"b"` zero-fill orphan section. BSS-type orphan placement case.

## `sources/binutils-gdb/ld/testsuite/ld-pe/orphane.s`
Another `.foo` data orphan, values 4. Used to compare ordering with `orphanb.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-inlineelines1a.s`
CodeView type stream with one `LF_STRING_ID` string `"hello"`. Used as merge/input seed for PDB inlinee lines tests.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-inlineelines1b.s`
Richer CodeView `.debug$T/.debug$S` input defining strings, checksums, function IDs, and `DEBUG_S_INLINEELINES` records for `proc1/proc2`. Purpose is PDB inlinee line table synthesis/merge correctness. Study record offsets and file IDs.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-strings1.s`
Simple CodeView string table containing `foo/bar/baz/qux`. Used for PDB string-table merging.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-strings2.s`
Second string table variant containing overlapping `bar/baz/qux` plus `quux`. Companion merge input.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-syms1a.s`
CodeView symbol/type input with one `S_GPROC32` for `proc2` and a `S_UDT` for struct `bar`, plus type records for a procedure and struct. Purpose is baseline PDB symbol/type linking.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-syms1b.s`
Very large CodeView symbol/type corpus covering local/global data, procs, thread vars, constants, func IDs, member func IDs, classes, structs, and real backing sections/symbols. Role is comprehensive PDB symbol-stream merging/GC testing. Study duplicated records, GC’d section `"gcsect"`, and type cross-links.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-syms2.s`
Another large CodeView symbol stream focusing on procedural records like `S_FRAMEPROC`, `S_LOCAL`, `S_DEFRANGE*`, inline sites, blocks, labels, thunks, build info, and matching type records. Purpose is PDB advanced symbol record handling. Risk/study: parent/end fixups and range/gap offsets.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types1a.s`
Small CodeView type stream defining volatile and const `long` via `LF_MODIFIER`. Used as a baseline type-merge input.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types1b.s`
Comprehensive CodeView type corpus: modifiers, pointers, procedures, arrays, bitfields, structs/unions/enums, method lists, vftables, nested types, long sizes, pointer-to-member forms. Role is broad PDB type linker test. Study type graph connectivity and padding.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types2a.s`
Minimal type stream with two `LF_STRING_ID` strings `"test"` and `"foo"`. Used as one side of type merge/dedup tests.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types2b.s`
Larger type stream featuring strings, `LF_SUBSTR_LIST`, build info, func IDs, classes, member functions, and method names. Companion to `2a` for merge/dedup of string/type IDs.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types3a.s`
Defines struct `foo`, string `"foo.h"`, and `LF_UDT_SRC_LINE` linking the type to source line 42. Purpose is UDT source-line type record handling.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb-types3b.s`
Same idea as `3a` but prepends an extra modifier type, shifting type indices. Role is ensuring `LF_UDT_SRC_LINE` still tracks the correct struct after merges/reindexing.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb1.s`
Defines `foo` with `.secrel32 bar`, `bar` in `.data`, and GC-discardable `baz` in `"gcsect"`. Purpose is basic PE PDB symbol/section mapping and GC removal.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb2a.s`
Defines `foo` referencing `bar` via `.secrel32` and an unreferenced `baz` in `"gcsect"`. Companion half of two-object PDB/GC test.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb2b.s`
Defines `bar` with filler longs. Provider side for `pdb2a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb3a.s`
CodeView `.debug$S` with string table, file checksums, and `DEBUG_S_LINES` for `main` and GC-discardable `gcfunc`, plus matching text. Role is line-table merge and GC pruning correctness.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pdb3b.s`
Additional string/checksum table with overlapping `"bar"` and new `"baz"`. Companion merge input for PDB line/file tables.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pe-aarch64.s`
Very small PE-AArch64 functional sanity test: `_start` moves constant to `x1`, branches to local `foo`, then returns. Purpose is “does PE-AArch64 basically link/disassemble” coverage.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pr19803.s`
Exports several DLL startup aliases, then `.rdata` symbol `_testval`. Role is startup-symbol alias and read-only data placement regression coverage.

## `sources/binutils-gdb/ld/testsuite/ld-pe/pr26659-weak-undef-sym.s`
x86_64 PE function `foo` tests weak undefined calls `bar1/bar2` through `.refptr.*` indirection and null checks. Purpose is correct weak-undef refptr emission and runtime behavior. Study `.linkonce discard` refptr sections.

## `sources/binutils-gdb/ld/testsuite/ld-pe/reloc.s`
PE data section stores linker-synthesized values like `__image_base__`, alignments, OS/subsystem versions, and addresses. Purpose is verifying special PE absolute symbols.

## `sources/binutils-gdb/ld/testsuite/ld-pe/reloc2.s`
Defines `_start`, stores both absolute pointers and RVAs to `_start` and `.` and a handcrafted `.reloc` block. Role is relocation-section parsing/emission correctness.

## `sources/binutils-gdb/ld/testsuite/ld-pe/secidx1.s`
Large PE `secidx` testcase: creates labels in `.text/.data/.rdata`, then encodes section indices for same-section, next-section, and external labels. Purpose is `IMAGE_REL_*_SECTION` relocation correctness and byte-position sensitivity.

## `sources/binutils-gdb/ld/testsuite/ld-pe/secidx2.s`
Provider of external labels `ext1/ext2/ext3` in `.text/.data/.rdata` for `secidx1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pe/secrel1.s`
Analogous to `secidx1.s` but uses `.secrel32` instead of `.secidx`. Purpose is section-relative offset relocation correctness for same/next/external sections.

## `sources/binutils-gdb/ld/testsuite/ld-pe/secrel2.s`
Provider of external symbols `ext24/ext2d/ext36/ext3f` for `secrel1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pe/symbols-ordinals-hints-call-imports.s`
Consumer referencing import address table entries `__imp_sym1..5` or underscored i386 forms. Role is verifying hint/ordinal ordering from export DEF on the import side.

## `sources/binutils-gdb/ld/testsuite/ld-pe/symbols-ordinals-hints-exports.s`
Defines export candidates `sym1..5` in scrambled order. Companion to DEF file that assigns non-monotonic ordinals/hints; used to inspect final export table order.

## `sources/binutils-gdb/ld/testsuite/ld-pe/symbols-ordinals-hints.def`
DEF file assigning ordinals/noname flags to some symbols. Test oracle for export ordering, ordinal assignment, and import hints.

## `sources/binutils-gdb/ld/testsuite/ld-pe/tlssec.s`
Defines PE entrypoint aliases and populates a `.tls` section under `_tls_used/__tls_used`. Purpose is TLS directory/section recognition in PE.

## `sources/binutils-gdb/ld/testsuite/ld-pe/vers-script-dll.c`
Massive DLL source exporting many empty functions via a macro. Role is stressing version-script/export filtering with a large, diverse symbol set. Study only symbol names; behavior is trivial.

## `sources/binutils-gdb/ld/testsuite/ld-pe/weakdef-1.s`
Weak definition `_wsym` lives in its own data COMDAT-like section; `_start` loads it and returns whether zero. Purpose is PE weak-definition resolution and section selection.

## `sources/binutils-gdb/ld/testsuite/ld-pie/pie.c`
Minimal `main` returning 0. Baseline C file for PIE link tests.

## `sources/binutils-gdb/ld/testsuite/ld-pie/start.s`
Defines `foo` with one byte in `.text`. Supplemental symbol provider for PIE tests.

## `sources/binutils-gdb/ld/testsuite/ld-pie/vaddr.s`
Defines `main/start/_start/__start` aliases at one byte. Used to test PIE virtual-address/entrypoint symbol handling.

## `sources/binutils-gdb/ld/testsuite/ld-pie/weakundef-data.c`
Weak undefined data symbol `undef_data`; `ptr_to_data` is initialized to its address and `main` prints `PASSED` if that pointer is `NULL`. Purpose is PIE weak-undef data relocation semantics.

## `sources/binutils-gdb/ld/testsuite/ld-pie/weakundef.c`
Function-pointer analogue of previous file for weak undefined function `undef_func`. Study relocation semantics for code vs data weak-undefs under PIE.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/common-1.c`
Defines tentative `foo` and prints `PASS` if `foo==1`. Used with a real definition object to test plugin/common symbol resolution.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/common-2a.c`
Tentative `foo` and prints `PASS` if `foo==0`. Companion to another tentative definition to test common symbol coalescing without strong defs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/common-2b.c`
Second tentative `foo` plus empty `func`. Provider for the previous common-symbol testcase.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/definition-1.c`
Strong definition `int foo = 1;`. Used with `common-1.c` to ensure strong beats tentative under plugin/LTO flows.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/dummy.c`
Explicitly empty C file. Placeholder for plugin-path tests needing an input file.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/dummy.s`
Empty assembler placeholder.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/func.c`
Small function returning external `retval`; comments say first line and file size are inspected by plugin test code. Role is plugin callback/claim-file test input. Study exact source stability requirements.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/func1p.c`
Defines `func1` with `protected` visibility returning `retval`. Purpose is visibility propagation through plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/func2i.c`
Defines `func2` with `internal` visibility. Companion visibility variant.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/func3h.c`
Defines `func3` with `hidden` visibility. Completes visibility matrix.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-10a.c`
`main` calls external `foo`. Paired with `lto-10b.c` to test straightforward cross-TU LTO codegen.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-10b.c`
Defines `foo` printing `"hello"` and returning 0. Provider for previous file.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-11a.c`
`main` calls `foo` and `bar`. Purpose is multi-TU LTO with two external functions.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-11b.c`
Defines `foo` printing its `__FUNCTION__`. One side of the previous split build.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-11c.c`
Defines `bar` analogously. Provider side.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12a.c`
Uses `malloc`, `__builtin_memcpy`, and checks global `value` stays `-1`; prints `OK`. Purpose is ensuring builtin expansion/optimization does not bind to a user `memcpy` unexpectedly under LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12b.c`
Defines `value = -1`. Shared state for the builtin-vs-user-memcpy test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-12c.c`
User-defined `memcpy` that copies bytes and sets `value = 1`. Should not be used when builtin folding is correct. Key risk/study: symbol interposition vs builtin lowering.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-13a.c`
`main` calls `foo` then `bar`. Another straightforward multi-TU LTO test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-13b.c`
Defines `bar` printing `"bar"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-13c.c`
Defines `foo` printing `"foo"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-14a.c`
`main` calls `foo`, then checks global `i == 0x1234` and prints `PASS`. Purpose is cross-TU constant-return propagation under LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-14b.c`
Defines `foo` as `i = bar();`. Middle TU in the propagation chain.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-14c.c`
Defines `i` and `bar()` returning `0x1234`. Provider side.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-15a.c`
`main` prints `PASS` and returns a division expression on `argc/argv`. Purpose is checking LTO/runtime support selection, especially integer division helpers.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-15b.c`
Defines `__udivdi3` to abort if called. If optimization/runtime lowering is correct, this helper should not be used in the test scenario.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-16a.c`
Defines empty `foo`. Minimal LTO input, likely for archive/member extraction behavior.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-16b.c`
Defines empty `bar`. Companion minimal input.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-17a.c`
Defines `bar`. Used with hidden declaration consumer to test visibility-aware LTO calling.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-17b.c`
Declares `bar` hidden and calls it from `foo`. Purpose is checking hidden binding survives LTO/plugin.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-18a.c`
Main driver selecting between recursive `f1/f2` based on `select()`, printing results. Role is mutual recursion and callgraph optimization test under LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-18b.c`
Defines recursive factorial-like `f1` that calls `f2`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-18c.c`
Defines recursive `f2` that calls `f1`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-18d.c`
Defines `select()` returning 0. Ensures default case runs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-19.h`
Header defining `struct re_dfa_t` and APIs `xregcomp/rpl_regcomp/rpl_regfree`. Shared ABI contract for the next three files.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-19a.c`
Allocates DFA, sets `sb_char` to static `utf8_sb_map`, and `rpl_regfree` prints `PASS` if pointer identity is preserved. Purpose is checking LTO does not break constant-address identity.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-19b.c`
Defines wrapper `xregcomp()` returning `rpl_regcomp()`. Simple cross-TU call path.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-19c.c`
Main allocates via `xregcomp()` and frees via `rpl_regfree()`. End-to-end driver for the identity test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-1a.c`
Defines `bar(y) = 30 / y`. Small arithmetic provider for LTO cross-file inlining/constant folding.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-1b.c`
`main` computes `bar(argc+1)` and returns it. Consumer half of the previous test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-2.c`
Single-file LTO sample calling `atoi` and `sin`, printing the result. Purpose is plugin interaction with libc/libm references.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-20a.c`
`main` returns `foo()`. Used with conditional provider to test `SHARED` macro behavior across plugin/shared links.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-20b.c`
`foo()` prints `PASS` and returns 0 when `SHARED` is defined, else prints `FAIL` and returns 1. Role is checking compile/link mode consistency.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-3a.c`
`main` calls `foo` and `bar`; basic multi-TU LTO smoke test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-3b.c`
Defines `foo` printing `"hello foo"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-3c.c`
Defines `bar` printing `"hello bar"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-4a.c`
`main` calls `foo`; consumer for a transitive-call LTO test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-4b.c`
Defines `foo` calling external `bar` then printing `"hello foo"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-4c.c`
Defines `bar` printing `"hello bar"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-5a.c`
`main` calls `foo`. Very small consumer for single-provider LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-5b.c`
Defines `foo` printing `"hello foo"`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-6.c`
Prints address/value of linker symbol `_etext`. Purpose is checking plugin/LTO does not lose standard linker-defined symbols.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-7a.c`
Defines `foo=-1`, calls `bar`, prints `OK`. Driver for constructor-order and global initialization through LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-7b.c`
Constructor `set_foo` writes `foo=30`. One variant of constructor side effects.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-7c.c`
Constructor writes `foo = foo2`. Alternate constructor chain using another global.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-7d.c`
Defines `foo2=2` and `bar()` aborting unless `foo==30`. Provider/validator for constructor behavior.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-8a.c`
Defines `baz(int)` printing the value; `main` calls `foo(42)`. Driver for hidden const function optimization in another TU.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-8b.c`
`foo(char)` calls hidden/const `bar()` and sets `i = c` in both branches, then calls `baz(i)`. Purpose is optimization across hidden const external decl.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/lto-9.cc`
Simple C++ class with virtual destructor instantiated in `main`. Role is vtable/Rtti emission sanity under LTO/plugin.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/main.c`
Prints external string `text` and returns `func()`. Core harness for plugin sample inputs `text.c` and `func.c`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12365a.c`
Sets `inside_main`, calls `main_test`, and defines `link_error` abort stub when not optimizing. Purpose is ensuring constant-folded builtins eliminate impossible `link_error` calls.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12365b.c`
Exercises `__builtin_memcpy/memset/bzero`, aliased `memcpy/bcopy/memset/bzero`, and `memcmp` on static arrays. Role is builtin folding/interposition correctness under LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12365c.c`
Implements `my_*` helpers and wrappers that abort if called while `inside_main`; used to prove builtins were folded away instead of calling wrappers.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12696-1.cc`
C++ LTO/link-reloc-only testcase allocating `new Bar()` where `Bar: Foo`. Purpose is PR12696 archive/LTO partitioning regression coverage involving vtables and constructors.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12758a.s`
Assembler object taking address of `memcmp`. Purpose is mixed asm/C symbol resolution with plugin-generated `memcmp`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12758b.c`
Plain C `memcmp` implementation. Provider for mixed asm/C symbol-address test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12760a.c`
Defines `foo()` calling external `bar()`. Consumer for `.gnu.warning.bar` plugin regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12760b.c`
Defines `bar()` and places warning string in `.gnu.warning.bar` (or AIX variant). Purpose is linker warning-section handling with plugin inputs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12942a.cc`
Main compares function pointer `test` to `b()` and prints `OK`; includes header with inline function containing a potentially optimized-away `link_error`. Role is C++ inline/LTO constant-folding regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12942a.h`
Defines inline `test()` with unsigned comparison that should fold and never call `link_error`; also typedefs `test_t`. ABI contract for following files.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12942b.cc`
Returns function pointer `test`. Companion TU for inline function-address equivalence.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12942c.cc`
Includes `pr12942b.cc` directly. Purpose is include-based duplicate/partition variant.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12975.c`
Defines `foo`, `bar`, and hidden `baz`. Simple visibility mix used for plugin symbol-table tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr12982.c`
Minimal `main` returning 0. Placeholder regression driver.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13066.cc`
Complex C++ ownership/list-structure test with templated `S<V>`, node type `H`, copy/assignment/destructor hooks, and `baz()` returning a temporary. Main checks final linked-list state and prints `OK`. Purpose is LTO correctness for constructors, copies, and DCE-sensitive side effects.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13183a.c`
Defines `foo()` returning 0. Provider for simple LTO symbol resolution regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13183b.c`
`main` returns `foo()`. Consumer half.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13201.c`
Computes `sin(x)` and prints `OK` if result positive. Purpose is LTO interaction with libm and constant/default paths.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13229.cc`
Inline `optimize_me_out()` calls `call_something(0)`; hidden `optimize_me_out2` conditionally compares function pointers; `test2` calls the inline. Purpose is optimization of dead comparisons/calls with hidden visibility.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13244.c`
Hidden external `fooblah`; `do_nothing(0)` should optimize away the store, and `bar()` only calls it. Purpose is hidden-variable reference elimination under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr13287.cc`
Minimal C++ `main`. Placeholder for a regression not visible in source.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr14918.c`
Minimal `main`. Another placeholder regression driver.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15146a.c`
References external `xxx` in `bar()` and has a `main` returning 0. Used with definition/nondefinition companions to test plugin archive/member extraction.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15146b.c`
Defines `xxx = 3`. Provider for previous file.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15146c.c`
Empty C file; placeholder member in the archive/link scenario.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15146d.c`
`main` returns external `xxx`. Consumer variant for the same symbol.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15323a.c`
Defines weak `foobar` incrementing `x` and `y`; main calls it and prints `OK` depending on whether strong override ran. Purpose is weak-overridden-by-strong behavior under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr15323b.c`
Strong `foobar` decrementing `x`. Override/provider for previous file.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16746a.c`
Only defines `.gnu.warning.foobar` string (or AIX form). Purpose is warning-section-only object in plugin scenarios.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16746b.c`
Defines same warning string plus real `foobar()`. Provider variant for warning emission tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16746c.c`
Calls `foobar()` only when `__builtin_constant_p(argc)` is true. Purpose is optimization-sensitive warning/reference retention.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16746d.c`
Complementary variant calls `foobar()` only when `!__builtin_constant_p(argc)`. Used to compare optimization reachability.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16846a.c`
`main` returns `bar()`. Consumer for TLS variable test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16846b.c`
`bar()` returns external TLS variable `foo`. Purpose is TLS symbol handling through plugin.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr16846c.c`
Defines `__thread int foo;`. Provider side.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr17973.s`
Data symbol `foo` points at `bar`. Simple assembler relocation test in plugin context.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr19317.c`
Minimal program printing `OK`. Likely a plugin smoke/regression placeholder.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20070a.c`
Prints external string `text`. Consumer half of plugin hook test variant similar to `main.c`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20070b.c`
Defines `func()` returning `retval`; comments say first line/file size are checked by plugin test code. Purpose is precise plugin callback regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20103a.c`
`main` calls `live()`. Driver for dead-code elimination across plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20103b.c`
Defines unused `dead()`. Candidate for garbage collection.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20103c.c`
Defines `live()` that calls `dead()`. Ensures `dead` stays reachable only through `live`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20267a.c`
Checks `global_var == 20` and prints `PASS`. Consumer for common/global definition propagation.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20267b.c`
Defines `global_var = 20`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20276a.c`
Same as PR20267a; separate regression ID for similar global handling.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20276b.c`
Defines `global_var = 20`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr20321.c`
Minimal `main`. Placeholder regression driver.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr21382a.c`
Defines `x()` printing `PASS`; main calls `y()`. Purpose is circular two-TU callgraph under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr21382b.c`
Defines `y()` calling `x()`. Companion provider.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22220.h`
Header with inline `goo()` returning address of TU-local static `xyz`, plus declarations of `doo()` and `boo()`. Key ABI point is inline static object identity.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22220lib.cc`
Defines `boo()` returning `goo()`. Library side of inline-static identity test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22220main.cc`
Main compares `boo()` and `goo()` and prints `PASS` if equal. Purpose is ensuring inline function-local static merges consistently across TUs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22502a.c`
Weak `foobar` increments volatile `x`; main expects strong override to decrement `x` to `-1` and prints `PASS`. Similar to PR15323 but with volatile and abort.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22502b.c`
Strong `foobar` decrementing volatile `x`. Override provider.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22721a.s`
Defines `__tls_get_addr` and alias `___tls_get_addr` to the same symbol. Purpose is symbol-alias handling for TLS runtime entrypoints.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22721b.c`
Defines TLS var `foo_var` and `_start()` returning it. Consumer of TLS runtime in plugin link.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22751.c`
Divides volatile `a/b` where types may be `__int128` if supported; prints `PASS` if quotient is 42. Purpose is libgcc helper/runtime selection under plugin.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22983a.c`
Prints values of `used`/non-`used` vars and functions from another TU. Purpose is verifying `__attribute__((used))` retention semantics under LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr22983b.c`
Defines two functions and two vars, only one of each marked `used`. Provider half for retention test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23309.c`
Minimal `main` plus standalone `KeepMe()`. Likely used to test symbol preservation/strip interactions.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460a.c`
Defines empty `x1`. One of several tiny objects for archive/member-selection regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460b.c`
Defines empty `x2`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460c.c`
Defines empty `x3`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460d.c`
Defines empty `x4`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460e.c`
Defines empty `x5`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23460f.c`
Defines empty `x6`. The 23460 set is about many tiny archive members.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23818a.c`
Defines empty `foo()`. Provider for simple callgraph/archive regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23818b.c`
Defines `bar()` calling `foo()`. Consumer half.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23935a.c`
Provides custom `puts` returning 0. Purpose is interposition/undefined resolution with plugin-generated references from `printf`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23935b.c`
`main` calls `printf("hi\n")`. Consumer side for libc symbol resolution/interposition behavior.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr23958.c`
Defines `dwarf_bytesize` and gives it versioned alias `dwarf_bytesize@@@ELFUTILS_0.143` via inline asm. Purpose is symver handling with plugin inputs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24406-1.c`
Defines `__wrap_read` printing `PASS`; `main` calls `read`. Purpose is `--wrap=read` handling with plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24406-2a.c`
Defines `__wrap_cook`, prints `PASS`, and calls `cook()` in main. Consumer for wrap-on-user-function test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24406-2b.c`
Defines `cook()` returning `-1`. Real target for the wrapper.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24486a.c`
Reads `FLAGS_verbose`, defines unused `unused()` calling `bar`, and main returns `a()`. Purpose is plugin GC/reachability with weak/unused externals.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24486b.c`
Defines `foo()` that conditionally calls weak `bar` if present. Provider side for weak-symbol reachability.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr24486c.c`
Defines `FLAGS_verbose`. Simple data provider.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25355.c`
Defines `nm_test_var` and initialized `nm_test_var2`. Purpose is nm/strip/plugin symbol visibility tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593a-1.c`
`main` calls `xxx`, `foo`, `bar`. One driver of a multi-file callgraph/partition regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593a-2.c`
Includes `pr25593a-1.c` directly. Variant testing duplicate source inclusion vs separate TU.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593b.c`
Defines `xxx()` calling `xyz()`. Intermediate node in the callgraph.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593c.c`
Defines empty `foo()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593d.c`
Defines empty `bar()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25593e.c`
Defines empty `xyz()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25618a.cc`
Includes headers and defines `bar()` calling `foo()`. Purpose is visibility/default-export handling across C++ TUs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25618a.h`
Declares `bar()` with default visibility.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25618b.cc`
Defines `foo()` returning 100.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr25618b.h`
Declares `foo()` with default visibility.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26163a.c`
Defines `f()` calling `g()` then incrementing `counter`. Consumer for wrap/alias/call-order regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26163b.c`
Defines `counter`, `real_g()` incrementing it, and main calling `real_g(); f();` expecting total 3. Purpose is interaction between direct and wrapped/redirected calls.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26262a.c`
Main calls `bar`, `foo`, `xxx`, and expects `counter==1`. Purpose is weak `bar` override semantics under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26262b.c`
Defines `foo()` incrementing `counter` and weak `bar()` aborting. If strong `bar` from main TU prevails, abort should not happen.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26262c.c`
Defines `xxx()` calling `bar()`. Transitive call path for previous test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26267a.c`
Same main pattern as PR26262a. Separate regression for non-weak `bar`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26267b.c`
Defines `foo()` incrementing `counter` and strong `bar()` aborting. Since main TU also defines `bar`, symbol resolution must prefer the right one.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26267c.c`
Defines `xxx()` calling `bar()`. Transitive path for strong-symbol test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26389.c`
Defines `char nm_test_var;`. Another nm/plugin symbol-kind testcase.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr26806.c`
`foo(int)` returns `getpid()` if `x` is compile-time constant, else 0. Purpose is builtin constant-propagation and libc call retention under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27311a.c`
Defines `inlib1`. One side of a visibility/export regression involving libraries vs executable definitions.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27311b.c`
Defines `inlib2`. Companion library symbol.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27311c.c`
Defines `inlib1` again plus `main`. Purpose is executable definition overriding library symbol.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27311d.c`
Defines hidden `inlib1` plus `main`. Visibility-sensitive variant of previous test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27441a.c`
Defines strong `func1` returning 1 and `func2` returning 2. Provider side for weak-vs-strong resolution.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27441b.c`
Defines weak `func1` returning 3. Should lose to strong definition from previous file.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr27441c.c`
`callthem()` returns `func1()+func2()`. Consumer verifying resolution outcome.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-1.c`
Defines `a1() = 1 + a0()`. First link in a deep call chain.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-2.c`
Defines `a2() = 1 + a1()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-3.c`
Defines `a3() = 1 + a2()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-4.c`
Defines `a4() = 1 + a3()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-5.c`
Defines `a5() = 1 + a4()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-6.c`
Defines `a6() = 1 + a5()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138-7.c`
Defines `a7() = 1 + a6()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28138.c`
Defines `a0()=0`; main checks `a7()==7` and prints `PASS`. Purpose is deep archive/LTO reachability across many TUs.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28264.c`
Uses `__attribute__((symver))` to define `foo@VERSION.1` and `bar@@VERSION.1`. Role is compiler-side symver emission through plugin.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28849a.c`
Defines `y()` calling external `should_be_dynamic_in_exec()`. Purpose is ensuring some symbol stays dynamic in executable.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28849b.c`
Defines `should_be_dynamic_in_exec()` and `main` calling `y()`. Companion executable side.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28879a.cc`
C++ function deleting `std::string*`. Used with simple `main` to test plugin/LTO plus C++ library symbols.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr28879b.cc`
Main constructs local `std::string`. Baseline driver.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr29086.c`
Defines `foo`, `main`, declares `__real_foo`, and defines `__wrap_foo` calling it. Purpose is same-file wrap support under plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr30281.c`
Mixes GNU inline `foo`, symver collector alias, and out-of-line `foo`. Purpose is tricky inline+symver symbol emission regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31482a.c`
Main calls `abort()`. Consumer for overridden abort implementation.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31482b.c`
Defines `abort()` printing `PASS` then exiting. Override provider.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31482c.c`
Alternative `abort()` printing `PASS1`. Used in variant/link-order tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31615a.c`
Main calls `bar()`. Consumer for strong/weak provider variants.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31615b.c`
Strong `bar()` printing `PASS`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31615c.c`
Weak `bar()` printing `PASS`. Visibility/resolution variant.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31615d.c`
Weak empty `bar()`. Another provider variant.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31644a.c`
Defines empty `bar()` and main printing `PASS`. Base executable side.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31644b.c`
Defines `foo()` calling `bar()`. Extra TU for reachability/GC tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31644c.c`
Weak empty `foo()`. Resolution variant against strong `foo` or unused paths.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31956a.c`
Defines `_cmocka_run_group_tests` stub, and `argv_parse_cmd()` calling `parse_line()`. Purpose is wrap handling in test frameworks.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31956b.c`
Defines `__wrap_parse_line`, a test function `foo()` calling `argv_parse_cmd()`, and main invoking `_cmocka_run_group_tests`. Driver for wrap resolution across indirect calls.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31956c.c`
Defines `__wrap_malloc` returning `NULL` for zero, else `__real_malloc`; main calls `malloc(30)`. Purpose is wrap support on libc allocator through plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr31956d.c`
Defines `__wrap_parse_line` and trivial main. Another minimal wrap test.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr32846a.c`
Defines `mkdir_parents()` calling `mkdir_p()`. Part of multi-step callgraph/GC regression.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr32846b.c`
Defines `hash_new()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr32846c.c`
Defines `kmod_new()` calling `hash_new()`.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr32846d.c`
Defines `do_lsmod()` calling `kmod_new()` and `do_static_nodes()` calling `mkdir_parents()`. Driver/midpoint for multi-edge reachability.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr32846e.c`
Defines `mkdir_p()`. Final provider in the callgraph.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr33246.c`
Defines empty `foo()`. Placeholder regression input.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/pr34088.c`
Calls `feclearexcept(FE_ALL_EXCEPT)` then prints `PASS`; comment explains glibc/libm linker-script crash regression with GCC 13+. Purpose is static-LTO interaction with builtin/libm symbol tables.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/run-ie.c`
Executable with `__thread int tls_ie` in `initial-exec` model, helper getters, and runtime checks printing `IE: 4`. Role is TLS IE correctness through plugin/LTO.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/strip-1a-fat.c`
Includes `strip-1a.c`; “fat” source variant for LTO/fat object stripping tests.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/strip-1a.c`
`foo1` calls `foo3`; `main` calls `foo2`. Part of small cyclic callgraph used to test strip/GC with plugin-generated objects.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/strip-1b-fat.c`
Includes `strip-1b.c`; fat-object variant.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/strip-1b.c`
`foo2` calls `foo1`; `foo3` is empty. Companion half of strip/GC callgraph.

## `sources/binutils-gdb/ld/testsuite/ld-plugin/text.c`
Defines `const char *text = "Hello world!\n";`. Provider for `main.c`-style plugin samples.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/abs-reloc.s`
PowerPC64 TOC/GOT absolute-relocation matrix: defines hidden `x`, TOC entries for `x/a/b/c`, data holding absolute pointers, and `_start` loading both TOC and GOT forms. Purpose is absolute relocation classification for hidden/local/external symbols. Study TOC vs GOT semantics.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/abs32-reloc.s`
32-bit analogue with data `.long` pointers to `x/a/b/c` and GOT loads in `_start`. Role is width-specific absolute relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/addpcis.s`
Power10 `addpcis` testcase building PC-relative addresses of `ext1/ext2/forw`, with large `.space` before `forw`. Purpose is branch-distance and `@ha/@l` PC-relative relocation handling.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-abs-branch-1.s`
AIX/XCOFF branch testcase calling `bar` with addends `-0x3000`, `+0x1000`, `+0x2800`, and plain. Role is absolute branch relocation/range handling under size-dependent ABIs.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-abs-reloc-1.s`
AIX data csect `foo[RW]` containing `.long bar`. Minimal absolute relocation in XCOFF data.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-core-sec-1.s`
Defines read-only csect `foo[RO]` with two words. Used to test AIX core section classification.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-core-sec-2.s`
Writable csect variant `foo[RW]`. Companion to RO variant.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-core-sec-3.s`
Common symbol `foo,8`. Third core-section class case.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-export-1a.s`
Defines AIX data symbols `lib1`, `_lib2`, and `lib3` in RW csects. Provider side for export-name tests, including underscore distinctions.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-export-1b.s`
References `lib1` and `_lib2` from data csects `main1/_main2`. Consumer for AIX export/import naming behavior.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-export-2.s`
Common symbol `x,4`; likely additional export visibility baseline.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-gc-1.s`
Rich AIX GC testcase: TOC entries, unused local/global funcs, init/fini functions, exported global, indirect funcs, and data block containing function pointer. Purpose is section garbage collection with XCOFF csects and TOC references. Study `.ref`, TOC, and exported root behavior.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-1.s`
AIX glink testcase defining `.f1/.f2/.f3` plus data `foo` containing pointers to `f1` and external `.ext`. Purpose is stub/descriptor generation for function pointers and external calls.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-2a.s`
Macro-heavy XCOFF file defining abs symbols, function descriptors/bodies, and data for `a*`, `b*`, `c*` with mixed global/weak binding. Role is large glink/export matrix provider.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-2b.s`
Defines plain PR code csects `.b1/.b2/.b3`. Companion providing actual code for some symbols referenced by descriptors.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-2c.s`
Another descriptor/data provider for `a*` and `c*` symbols. Used with 2a/2b/2d to test duplicate/weak/export resolution.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-2d.s`
Main PR csect calling `.a1/.a2/.a3/.b1.../.c3`. Consumer driving glink stub generation across abs/function/data symbol kinds.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-3.s`
Simple external branch from `__start` to `.f`. Purpose is minimal glink generation for unresolved external function descriptor.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-3a.s`
Defines code `.g` and descriptor `g[DS]`. Provider for glink cross-descriptor call.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-glink-3b.s`
Defines `.f` calling external `.g`, plus descriptor `f[DS]`. Companion consumer/provider in the glink path.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-largetoc-1.s`
AIX large-TOC testcase: data `a`, TOC entries `a[TE]/b[TE]`, function descriptor `foo`, and `.foo` accessing both entries with `@u/@l`. Purpose is large TOC reference handling and TE relocations.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-lineno-1.s`
XCOFF line-number testcase with `.file`, `.function`, `.bf/.ef`, and `.line` directives across `.foo` and `.main`. Purpose is line table emission/linking.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-neg-reloc.s`
Defines function descriptor `foo`, code `.foo`, and RO csect `_GLOBAL__F_foo` containing negative reloc `LFB..0-$`; also `.ref`s constructor symbol. Role is negative relocation and retention when exporting `foo`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-no-dup-syms-1a.s`
Defines global `x` and data `x1` referencing `x` and `foo`. Purpose is duplicate-symbol resolution across multiple objects sharing `x`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-no-dup-syms-1b.s`
Second definition of global `x` and `x2` referencing `x` and `foo`. Companion for duplicate-detection behavior.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-ref-1.s`
Many PR csects with TOC loads and `.ref` edges (`foo2` refs `foo4,foo6`; `foo5` refs `foo3`; `foo1` trailer refs `foo2`). Purpose is AIX `.ref`-driven reachability/GC. Study how TOC/data root `stuff` interacts.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-rel-1.s`
Data csect `foo` storing `.puts` and `foobar`. Minimal AIX relocation testcase with dot-symbol and plain symbol.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-tls-reloc.s`
Large XCOFF TLS matrix: external/internal tdata, external tbss, many `.tc` entries using `@m/@ld/@ie/@le`, module handle `_$TLSML`, and helper macros generating GD/LD/IE/LE access code. Purpose is comprehensive AIX TLS relocation coverage. Study which relocations target csects vs external symbols.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-tls-section.s`
Creates `.tbss` via `.comm`/`.lcomm` and `.tdata` via `bar[TL]`. Purpose is section-kind recognition for TLS on AIX.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-toc-1a.s`
Generates enough TOC entries and loads in `.f1` to fill near TOC limit, then defines descriptor `f1[DS]`. Purpose is TOC overflow/largetoc handling.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-toc-1b.s`
Same but TOC entry values OR with `0x10000`, varying entry uniqueness/content. Companion largetoc stress case.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-1a.s`
Defines mix of common, global, weak csect, and weak common symbols `a..h`. Purpose is XCOFF weak/common resolution matrix.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-1b.s`
Companion object providing strong/weak/common alternatives for the same symbols. Study final winner rules across common and csect definitions.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-2a.s`
Defines weak/global absolute symbols `c1..c4` and weak/global descriptor/data-like symbols `d1..d4`. Purpose is symbol-resolution matrix for absolute vs csect-backed values.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-2b.s`
Companion with opposite bindings/values for same `c*`/`d*` symbols. Role is winner selection under mixed weak/global cases.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-2c.s`
Consumer object `foo[DS]` storing all `c*` and `d*` symbols. Used to inspect final resolved values.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-3a.s`
Defines absolute globals `x1/x2` and RW csect `x3`. Provider for TOC and weak resolution in next file.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/aix-weak-3b.s`
Defines global `x1`, weak `x2`, TOC entries for `x1/x2/x3`, and PR main loading them. Purpose is TOC resolution when some symbols are weak/absolute vs data-backed.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo-nul.s`
Text `nop` plus empty `.PPC.EMB.apuinfo` section with header/name. Purpose is handling dummy embedded APUinfo sections.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo-nul1.s`
Same APUinfo content but with `_start` label. Entrypoint variant.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo-vle.s`
Defines VLE instruction `se_blr` in `apuinfo_vle`. Purpose is detecting VLE in APUinfo/property generation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo-vle2.s`
Uses assorted VLE/embedded instructions (`evstdd`, `mfbbear`, `mfpmr`, `dcbtstls`, `se_rfmci`). Role is richer APU capability signature testcase.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo1.s`
Uses SPE/isel/efs instructions and defines `_start`. Purpose is APUinfo generation for certain PowerPC embedded features.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/apuinfo2.s`
Uses instruction mix including `rfmci` instead of `se_rfmci`; another feature-signature variant.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-12-1.s`
Single `.gnu_attribute 12,1`. Purpose is GNU attribute merge/conflict testing.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-12-2.s`
Same attribute tag 12 with value 2; conflict/merge counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-4-0.s`
`.gnu_attribute 4,0`; one point in attribute matrix.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-4-1.s`
Value 1 variant.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-4-2.s`
Value 2 variant.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-4-3.s`
Value 3 variant; together these exercise merge/error rules.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-8-1.s`
`.gnu_attribute 8,1`; part of another attribute merge matrix.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-8-2.s`
Value 2 companion.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/attr-gnu-8-3.s`
Value 3 companion.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/big.s`
`.text` with 32 MiB of space. Pure size/range stress input for branch/stub generation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/callstub-1.s`
PowerPC64 ELFv2/notoc testcase with calls `f1`, `f1@notoc`, `f2@notoc`, and a PC-relative GOT load `pld 3,ext@got@pcrel`. Purpose is call stub generation when pcrel instructions exist.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/callstub-2.s`
Similar notoc call-stub testcase on `.machine power10` but without pcrel load. Used to compare stub choice/sizing.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/defsym.s`
Calls `foo` and `bar`, defines ELFv2-style `foo`, and stores pointers to both in data. Purpose is interaction with linker `--defsym` or undefined `bar` while keeping function/data relocations together.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/dotsymref.s`
ELFv1 object containing `.quad .foo` without defining `.foo` here. Purpose is dot-symbol reference handling in relocatable links.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/elfv2-2a.s`
Defines `f1` and `f2` with differing localentry values, then emits quads for `f1/f1@localentry/.../f4@localentry`. Purpose is testing how localentry relocation values are materialized.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/elfv2-2b.s`
Defines `f3` and `f4`, with `f4` having localentry 0. Provider half for `elfv2-2a.s`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/elfv2.s`
ELFv2 function `f1` with TOC prologue, recursive self-call, TOC load of `x`, calls to `f2/f3/f4/f5`, and `f5` with localentry 1. Purpose is localentry/stub/TOC handling across several callee styles.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/empty.s`
Empty placeholder PowerPC input.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/ext.s`
Defines ELFv2 function `ext` with TOC prologue. Common external callee for many notoc/callstub tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/funref.s`
Data table `func_tab` pointing to `my_func` in writable data. Used to test function-pointer representation under different ABIs.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/funref2.s`
Same function table but in `.rodata`. Read-only variant for function pointer representation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/funv1.s`
ELFv1 function with `.opd` descriptor `my_func` pointing to code `.my_func`. Provider for function-reference tests under old ABI.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/funv2.s`
ELFv2 direct-code `my_func`. Companion provider for function-reference differences.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/group1.s`
COMDAT `.text` section defining `foo` with localentry equal to offset from label `0:`. Purpose is COMDAT selection with one localentry style.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/group2.s`
COMDAT `foo` with localentry 0. Variant for duplicate COMDAT resolution.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/group3.s`
COMDAT `foo` with localentry 1. Third variant in COMDAT/localentry merge tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/inline.s`
Manual PPC64 inline PLT sequence using `.reloc` markers `R_PPC64_PLTSEQ`/`PLTCALL` around `addis/ld/mtctr/bctrl`. Purpose is linker recognition of inline PLT call sequences and transformation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/inlinepcrel.s`
PC-relative/notoc inline PLT call sequence using `pld` and `R_PPC64_PLT_PCREL34_NOTOC`. Companion to previous file for pcrel inline-call optimization.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/localgot.s`
Single `ld 3,x@got(2)` from label `x:` in same function. Purpose is local GOT access handling, especially odd 64-bit use on 32-bit noted in comment.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/nodotsym.s`
ELFv1-like `.opd` entry `foo` referencing local label `.L.foo`, but no external `.foo` symbol. Purpose is function descriptor handling without dot-symbol export.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/non-contiguous-powerpc.s`
Splits branch source and target across `.text.one` and `.text.two`. Purpose is multi-section branch relocation on PowerPC.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc.s`
Large ELFv2/notoc matrix: functions `f1/g1` use `@notoc` calls; `f2/g2` are normal TOC functions calling both notoc and TOC variants; `_start` has CFI and self-branch. Purpose is stub generation and notoc interworking. Study which calls require stubs.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc2.s`
Tests pcrel address forms `pld/paddi` and a weak `puts@notoc` call with embedded string. Purpose is notoc call generation with local pcrel constants and weak extern.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc3.s`
Like `notoc.s` but `_start` additionally has `pld 3,_start`, making a pcrel load in a CFI-marked function. Role is notoc + pcrel interaction.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/oldtlslib.s`
ELFv1-style `.opd` descriptors for `__tls_get_addr`/`__tls_get_addr_opt`, plus TLS vars `gd/ld` and trivial code bodies. Provider library for old-style TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/pcrelopt.s`
Huge matrix of `pld sym@got@pcrel` followed by many loads/stores with `R_PPC64_PCREL_OPT` annotations, including offset/label variations and cases that should and should not optimize. Purpose is exhaustive pcrel GOT-indirect-to-relative optimization coverage. Study comments: they explain intended transformation rules.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/plt1.s`
Computes GOT via link-register trick then branches to `_exit@plt`, looping back. Purpose is classic PLT/GOT creation test on 32-bit/ELF PowerPC.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/ppc476-shared.s`
Places multiple `lis/addi x@ha/@l` pairs at large offsets and later a PC-relative LR-based computation to `x`, with `x` in `.bss`. Purpose is PPC476 shared-reloc range testing over large distances.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/pr23937.s`
Defines GNU IFUNC `magic` via resolver returning `implementation`; `main` calls `magic`; strings in `.rodata`. Purpose is PPC64 IFUNC call/resolver handling with localentry/TOC prologues.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/pr28827-1.s`
Massive PPC64 `_start` with 3000 PLT calls, CFI, padding, and many tiny dummy functions to create `.eh_frame` GC changes. Purpose is reproducing stub sizing errors when .got-to-.plt distance changes after frame GC. Study comments; they explain the bug precisely.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/pr28827-2.s`
Branches between `_start`, `far1`, and `far2` in separate sections. Companion input for long-branch stub sizing/regression.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/relax.s`
Calls `near` and `far` twice then loops. Minimal branch relaxation testcase.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/relbrlt.s`
Huge-distance PPC branch testcase calling `far`, `far2far`, and `huge` with large padded sections between them. Purpose is generating long-branch stubs at multiple scales.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/reloc.s`
Creates relocations from custom sections `echidna` and `platypus` to `.text`, then branches to `_start@plt`. Purpose is section-relocation sorting/classification plus PLT reloc.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/relocsort.s`
Deliberately out-of-order `.reloc` directives for many PPC64 relocation types. Purpose is ensuring `ld -r` sorts relocations correctly. Study the offset/type ordering.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/sdabase.s`
Stores `_SDA_BASE_` and `my_sdata` in `.sdata`. Purpose is verifying linker-defined SDA base symbol placement.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/sdadyn.s`
Single `lwz 3,lib_var@sda21(0)`. Consumer for small-data dynamic reference test.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/sdalib.s`
Defines small object `lib_var`. Provider for `sdadyn.s`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/startstop.s`
Weakly references `__start_xx/__stop_xx`, then loads their GOT pcrel addresses; defines three unique `xx` sections with bytes. Purpose is start/stop symbol synthesis for unique sections.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/startv1.s`
ELFv1 `_start` descriptor in `.opd` pointing to `.L_start`, which branches to `_start`. Purpose is start symbol representation under ELFv1.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/startv2.s`
ELFv2 direct-code `_start` branching to itself. Baseline start symbol under ABI v2.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/symtocbase-1.s`
Creates large `.toc`, descriptor-like symbol `x`, data symbol `i`, stores `.TOC.@tocbase`, `.x@tocbase`, `.y@tocbase`, and code `.x` loading `i` from TOC. Purpose is `@tocbase` value consistency across large TOCs/objects.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/symtocbase-2.s`
Companion large `.toc` object for symbol `y`, also storing `@tocbase` values. Used with file 1 to compare cross-object tocbase computations.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tls.s`
Comprehensive PPC64 TLS matrix over global and local `.tbss/.tdata` symbols using GD, LD, IE, and LE sequences, with optional `TLSMARK` call markers. Purpose is baseline TLS relocation/optimization coverage. Study each relocation comment in place.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tls32.s`
32-bit PPC analogue of `tls.s`, using `.got2`, LR-derived TOC, and 32-bit relocation forms. Purpose is width-specific TLS matrix testing.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tls32ldgd.s`
PR30697-specific 32-bit hidden TLS symbol `x` exercised through both `@tlsgd` and `@tlsld` then `@dtprel` access. Purpose is hidden-symbol GD/LD optimization correctness.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsdesc.s`
Minimal PPC64 TLS descriptor call: `addi 3,2,gd@got@tlsgd; bl __tls_get_addr_desc(gd@tlsgd)`. Purpose is TLSDESC relocation/stub generation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsdesc4.s`
Extends `tlsdesc.s` with a far second text section doing the same call, to force long-branch or stub behavior for TLSDESC sequences.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsdll.s`
ELFv2 shared-library provider defining `__tls_get_addr`, `__tls_get_addr_opt`, and TLS vars `gd/ld`. Used by TLS consumer tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsdll_32.s`
32-bit provider counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsgd.s`
PPC64 GD-model coverage across small-model TOC pair, medium-model GOT, and PC-relative forms for symbols `a/b/c/d`. Purpose is ensuring all GD spellings work and can coexist.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsget.s`
Tests both pcrel and classic GD calls to `__tls_get_addr`, then calls an IFUNC `fun` via notoc and normal call. Purpose is interaction of TLS calls with IFUNC/notoc machinery.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsie.s`
PPC64 IE-model matrix over small-model TOC, medium-model GOT, and pcrel, then many accepted final instructions in an IE optimization sequence. Purpose is exhaustive IE-to-LE optimization recognition. Study the comment about register-value differences after optimization.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsld.s`
PPC64 LD-model coverage across TOC, GOT, and pcrel forms, including later `@dtprel` accesses. Purpose is LD relocation/optimization correctness.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsldopt.s`
Optimizable PPC64 LD/GD sequences around `PrettyStackTraceHead` in `.tbss`. Purpose is checking linker relaxation from LD/GD to more direct access patterns.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsldopt32.s`
32-bit analogue of previous optimization testcase.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlslib.s`
ELFv1 `.opd` provider for `__tls_get_addr`, `__tls_get_addr_opt`, and TLS vars `gd/ld`. Shared-library style base for TLS tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlslib32.s`
32-bit library/provider counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsmark.s`
PPC64 test with both marker-based and direct TOC-based TLS calls (`x@tlsgd`, `.LC0@tlsgd`, etc.), mixing global and local-dynamic sequences. Purpose is verifying linker matches marker relocs to the right call/access pattern.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsmark32.s`
32-bit variant of marker-based TLS sequence.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt1.s`
Documented negative optimization testcase: one GD arg-setup instruction feeds two old-style `__tls_get_addr` calls without markers, so no TLS relaxation should occur. Study comments; they define the intended non-optimization rule.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt1_32.s`
32-bit analogue of previous negative case.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt2.s`
Another negative case: two arg-setup instructions can feed one old-style `__tls_get_addr` call, so linker should not optimize. Purpose is ambiguity detection.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt2_32.s`
32-bit counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt3.s`
Negative case with control flow selecting between GD setups for `gd` and `gd0` before separate calls. Purpose is ensuring optimizer respects branches and symbol ambiguity.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt3_32.s`
32-bit counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt4.s`
Positive marker-based versions of the previous ambiguous patterns; since calls are annotated with `(...@tlsgd)`, optimization becomes safe. Purpose is proving marker relocs enable otherwise impossible relaxations.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt4_32.s`
32-bit positive-marker counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt5.s`
Simple TLS GD call followed by weak external `aaaaa` call under CFI. Purpose is ensuring TLS optimization coexists with later ordinary weak calls.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlsopt5_32.s`
32-bit prologue/epilogue variant doing a GD call via PLT and returning. Baseline for 32-bit TLS opt around function frames.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tlstoc.s`
PPC64 TLS access via explicit TOC entries rather than `@got@tls*` syntax, covering GD, LD, IE, and LE. Purpose is alternate-reloc spelling coverage and TOC-based TLS reloc handling.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocnovar.s`
Function `_start` loads `x@toc(2)` where `x` is a TOC entry defined as an object in `.toc`. Purpose is TOC optimization when referenced symbol is itself in `.toc`, not backing another variable.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt.s`
PPC64 TOC/GOT optimization matrix over small data and TOC entries `x1..x6/x4t..x6t`, with comments describing which sequences can drop GOT/TOC entries. Purpose is validating peephole TOC/GOT optimization rules. Study comments carefully.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt2.s`
Defines global TOC entry `xt` pointing to `x`; `_start` loads it via `@toc@ha/@l`. Purpose is optimization behavior for global TOC entry symbols.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt3.s`
Local-label TOC entry variant (`0:`) loaded via `@toc`. Role is local-symbol counterpart to previous file.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt4a.s`
Single small-TOC access `ld 9,xt@toc(9)`. Companion consumer in mixed-code-model TOC optimization warning test.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt4b.s`
Defines global TOC entry `xt: .quad x` and comments about mixed code models causing “defined on removed toc entry” warnings. Purpose is regression documentation for cross-object TOC analysis limits.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt5.s`
Reduced variant of `tocopt.s` without unexpected TOC/GOT instructions, enabling fuller optimization. Purpose is cleaner positive case for entry elimination.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt6-inc.s`
Macro include file generating descriptors, forwarding wrappers, GOT-using functions, COMDAT `in123/in23`, and huge GOT consumers. Infrastructure for multi-file TOC optimization/COMDAT tests. Study macros `start/end/forward/usegot`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt6a.s`
Includes macros, instantiates `in123`, and `gobblegot f1`. One participant in multi-object TOC pressure/COMDAT retention test.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt6b.s`
Instantiates `in123`, `in23`, `gobblegot f2`, and wrapper `g2 -> in23`. Companion object expanding the call graph.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt6c.s`
Instantiates `in123`, `in23`, `gobblegot f3`, and `main` calling `f1/f2/f3/g2/in23`. Driver for the multi-object TOC optimization scenario.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt7.s`
Extended TOC/GOT optimization matrix covering update and many load/store opcode forms, with comments noting when optimization is unsafe because a base register may remain live. Purpose is opcode-by-opcode optimizer validation.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocopt8.s`
Another TOC/GOT matrix focusing on cases where a TOC entry must stay because of other accesses to the same entry/symbol. Purpose is dependency-aware entry-retention optimization.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocsave1.s`
ELFv1 testcase using `R_PPC64_TOCSAVE` reloc both in prologue and after a call to `foo`. Purpose is linker recognition of TOC-save slots under ABI v1.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocsave2.s`
ELFv2 analogue with one call marked TOCSAVE and a later unmarked call. Purpose is ensuring only marked sequences participate in TOC-save logic.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocsavelib.s`
Defines trivial `foo` used by TOCSAVE call tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tocvar.s`
Like `tocnovar.s` but `x` is global in `.toc`. Purpose is TOC-variable access classification with exported TOC symbol.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tprel.s`
Minimal TPREL load using register placeholder `REG` and `wot@tprel@ha/@l`. Purpose is valid local-exec TLS relocation sequence.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/tprelbad.s`
Invalid local-exec form using `lis/addi` without the required thread-pointer base. Negative testcase for TLS relocation diagnostics.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/undefweak.s`
Weak undefined `a,b`; data stores pointer to `a`; `_start` branches to `b`. Purpose is PPC undefined-weak relocation behavior for both data and calls.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-multiseg-6a.s`
VLE interrupt-vector/multisegment input with `.iv_handlers`, `.text_iv`, and data. Purpose is ensuring separate VLE output sections become separate load segments.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-multiseg-6b.s`
Normal PPC instructions in `.text`; likely non-VLE companion to multisegment test.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-multiseg-6c.s`
Another identical normal `.text` fragment; used as additional segment material.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-multiseg-6d.s`
Standalone `.text_iv` VLE setup code referencing `IV_table`. Companion fragment in multisegment tests.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-multiseg.s`
Original combined VLE multisegment testcase that mixes generic VLE text, interrupt handlers, IV setup, and data. Study section separation across `.iv_handlers` and `.text_iv`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-1.s`
VLE branch relocation testcase: `se_b/se_bl/se_bc` to local subroutines plus `e_b/e_bl/e_bc/e_bcl` to external `sub3/4/5`. Purpose is VLE branch relocation coverage.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-2.s`
Huge immediate-relocation matrix using `@l/@h/@ha` and `@sdarel` on multiple VLE arithmetic/compare instructions. Purpose is verifying VLE immediate relocation encoding across opcodes.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-3.s`
Uses `e_add16i ... @sda21` against external sdata/sdata2/sdata0 symbols. Purpose is SDA21 relocation coverage for VLE.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-def-1.s`
Defines external VLE branch targets `sub3/sub4/sub5`. Provider for `vle-reloc-1.s`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-def-2.s`
Defines symbols `low/high/high_adjust` and their `sdarel` variants in `.sdata/.sdata2/.data`. Provider for immediate relocation matrix.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vle-reloc-def-3.s`
Defines many sdata/sdata2/sdata0/sbss symbols for SDA21 tests. Provider for `vle-reloc-3.s`.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks-relax-2.s`
PowerPC VxWorks branch/`lis+la` relaxation testcase with external `undefined` and far `elsewhere`, separated by 64MB padding. Purpose is branch and address-materialization relaxation at long range with unresolved symbol present.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks-relax.s`
Same as previous without the unresolved `undefined` call. Baseline long-range VxWorks relaxation case.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks1-lib.s`
VxWorks PPC library function `foo` using `__GOTT_BASE__/__GOTT_INDEX__`, updating common `x`, and calling local/global/external functions, with data containing `slocal` pointer. Role is GOT/PLT/textrel test on PPC VxWorks.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks1-lib.td`
Expected dump fragment indicating `TEXTREL`. Test oracle, not code.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks1.s`
Executable-side PPC VxWorks input calling `foo@plt`, `sexternal@plt`, and `sglobal@plt`, plus defining `sexternal`. Consumer for previous library object.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/vxworks2.s`
Minimal `_start` returning with `blr`. Baseline VxWorks input.

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/weak1.s`
Declares weak symbols `x1..x4` with different visibilities, then accesses them via pcrel GOT, GOT, and split GOT-HA/L. Purpose is undefined weak + visibility handling in GOT creation.

## `sources/binutils-gdb/ld/testsuite/ld-pru/emit-relocs-1a.s`
PRU testcase with mergeable string/word sections and data references to section-local symbols `A..E`. Purpose is `--emit-relocs` behavior with merged sections and self-relative data.

## `sources/binutils-gdb/ld/testsuite/ld-pru/emit-relocs-1b.s`
Companion mergeable-section object with overlapping but different strings/word data. Used to test reloc emission after merge/dedup.

## `sources/binutils-gdb/ld/testsuite/ld-pru/ldi32.s`
Single `ldi32 r16, long_symbol`. Purpose is PRU 32-bit immediate relocation.

## `sources/binutils-gdb/ld/testsuite/ld-pru/ldi32_symbol.s`
Defines absolute `long_symbol = 0xDEADBEEF`. Provider for previous file.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_s10.s`
PRU `.init0` code using `qba ext_label` and `qba ext_label + 16`. Purpose is signed-10-bit PC-relative relocation handling with addends.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_s10_label.s`
Defines `ext_label` and a few `nop`s. Provider for `pcrel_s10.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_u8-illegal.s`
Negative PRU test: `loop foo, r20` where `foo` is before current location. Purpose is illegal unsigned-8 PC-relative range detection.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_u8-illegal2.s`
Another negative loop case with `loop L0, r0` at same label. Boundary/illegal self-target test.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_u8-illegal3.s`
`loop L1, r0` where `L1` is immediate next label. Another illegal/edge case for loop target encoding.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_u8.s`
Positive loop test targeting `end_loop` after a few `nop`s. Baseline unsigned-8 PC-relative relocation case.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pcrel_u8_label.s`
Defines `end_loop`. Provider for the positive loop test.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pmem.s`
Defines absolute symbols `byte_sym/short_sym/long_sym`, text label `_text_label`, and one `nop` before it. Provider for `%pmem` relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pmem_symbol.s`
Uses `%pmem(_text_label)` in immediate and data contexts. Purpose is PRU program-memory relocation coverage for 16/32-bit encodings.

## `sources/binutils-gdb/ld/testsuite/ld-pru/pru_irq_map.s`
Defines `_start`, a data object, and a `.pru_irq_map` section with five bytes. Purpose is special-section preservation/format handling for PRU interrupt maps.

## `sources/binutils-gdb/ld/testsuite/ld-pru/relax_ldi32.s`
Large PRU relaxation testcase mixing `ldi32` to long/short symbols, constants, `%pmem`, and loop/branch offsets, plus data references to labels and PMEM expressions. Purpose is checking when `ldi32` can relax to shorter forms and how addends are handled.

## `sources/binutils-gdb/ld/testsuite/ld-pru/relax_ldi32_symbol.s`
Defines `long_symbol` and `short_symbol` constants. Provider for `relax_ldi32.s`.

## `sources/binutils-gdb/ld/testsuite/ld-pru/reloc.s`
Defines absolute `byte_sym/short_sym/long_sym`. Base provider for PRU width-relocation tests.

## `sources/binutils-gdb/ld/testsuite/ld-pru/reloc_symbol.s`
Consumes the previous absolute symbols via `.byte/.short/.long` in aligned and unaligned contexts. Purpose is relocation-width correctness under mixed alignment.

## `sources/binutils-gdb/ld/testsuite/ld-pru/u16.s`
Single `ldi r16, short_symbol`. Purpose is 16-bit immediate relocation.

## `sources/binutils-gdb/ld/testsuite/ld-pru/u16_symbol.s`
Defines `short_symbol = 54321`. Provider for `u16.s`.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/absolute-no-relative.s`
RISC-V `lga` accesses to absolute symbol aliases `symbol_abs` and `__symbol_abs__`, with `.set symbol_abs,0x100`. Purpose is ensuring absolute symbols do not become relative relocations.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/align-small-region.s`
Defines `_reset` in `.entry` aligned to 32 bytes and tails to `_start`. Purpose is small-region alignment/placement coverage.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-01a.s`
RISC-V attribute `arch = rv32i2p1_a2p0`. One side of an attribute-merge equality test.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-01b.s`
Same arch string; merge should succeed trivially.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-02a.s`
Arch string with `a` extension present. Used against a file lacking `a` to test superset/subset merge.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-02b.s`
Arch string without `a`; counterpart to previous file.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-03a.s`
Arch string includes user extension `xfoo2p0`. Purpose is user-extension merge behavior.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-arch-03b.s`
Different user extension `xbar2p0`. Conflict/union counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-priv-spec-a.s`
Priv-spec attributes 1.10. Baseline merge case.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-priv-spec-b.s`
Same 1.10 attributes; compatible counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-priv-spec-c.s`
Priv-spec 1.11; mismatch variant.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-priv-spec-d.s`
No priv-spec attributes. Used to test default/empty merge behavior.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-stack-align-a.s`
Sets `stack_align = 16`. Baseline stack-alignment attribute merge case.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-stack-align-b.s`
Same value 16; compatible counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-stack-align-failed-a.s`
Stack alignment 16; used against mismatching value.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-stack-align-failed-b.s`
Stack alignment 4; incompatible counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-01a.s`
Sets `unaligned_access = 1`. One point in strict-alignment attribute matrix.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-01b.s`
Same value 1; compatible pair.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-02a.s`
Value 1 against an empty counterpart to test default merge.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-02b.s`
Empty counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-03a.s`
Value 1 used against explicit 0 to test conflict/priority.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-03b.s`
Explicit `unaligned_access = 0`; mismatch counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-04a.s`
Value 0 baseline.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-04b.s`
Same value 0.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-05a.s`
Value 1, another merge scenario.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-strict-align-05b.s`
Same value 1.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-user-ext-rv32i2p1_a2p0.s`
Arch string with user-visible base extension version set. Paired with next file for extension-version merge behavior.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-merge-user-ext-rv32i2p1_a2p1.s`
Same but `a2p1`; version mismatch counterpart.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/attr-phdr.s`
Defines arch attribute, `.option nopic`, and tiny `_start`. Purpose is ensuring RISC-V attributes can coexist with PHDR/script tests.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/c-lui-2.s`
Code begins with `lui/addi` to `foo`, then large skip so `foo` lands near compressed-immediate limits. Purpose is C-extension relaxation of `lui` sequences with distance-sensitive constants.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/c-lui.s`
Simple `lui` instructions with different registers/immediates, including invalid-to-compress cases (`x0`, `x2`, zero immediate). Purpose is compressed-LUI relaxation diagnostics/selection.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/call-relax-0.s`
Calls `cc` from `.text.hot` and `dd` from `.text`. Consumer half for call-relaxation across sections.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/call-relax-1.s`
Defines `align1` with 32-byte alignment and `csrr`. Used to create spacing for call relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/call-relax-2.s`
Defines `align2` with small alignment and huge fill. Purpose is forcing long distances in the call-relax test.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/call-relax-3.s`
Defines targets `cc` and `dd`; `cc` has two `csrr`, `dd` returns. Provider side for call-relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/code-model.s`
Parameterized RISC-V code-model matrix for `medany` vs `medlow`, `pic` vs `nopic`, and optional undefined weak `symbolW`. Uses `la/lla` or `%hi/%lo` to address global/local symbols. Purpose is code-model relocation selection. Study preprocessor branches.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/data-reloc.s`
Parameterized data-relocation emitter producing address, absolute, or undefined symbol references via `.word/.quad`. Purpose is validating data relocation kinds under various symbol classes.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/disas-jalr.s`
Skips 4096 bytes then `call _start`. Purpose is disassembly/relaxation of far self-call into `jalr`-style sequence.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/discard.s`
Defines local/global/hidden/abs/weak-undef symbols, then multiple `.discard.*` sections referencing them through GOT and data. Purpose is verifying relocations in discarded sections do not leak unwanted dynamic state. Study `_DYNAMIC` reference handling.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/gp-test.s`
Defines object `blah` in `.data`. Likely used with linker scripts to observe `gp` placement; source itself is only a small global datum.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-nonplt.s`
Defines IFUNC `foo` via `foo_resolver`; `bar` loads `foo` through GOT and loads `foo_addr` from data. Purpose is non-PLT IFUNC relocation behavior.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-overwrite.s`
Defines IFUNCs `foo1/foo2/foo3`; `bar` loads GOT for `foo1`, calls `foo1` and `foo1@plt`, loads GOT for `foo2`, and data points at `foo3`. Purpose is checking multiple IFUNC relocation sites and overwrite/update behavior.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-plt-01.s`
IFUNC `foo`; `bar` loads `foo` from GOT, computes its PC-relative address, then calls `foo` and `foo@plt`. Purpose is comparing direct, GOT, and PLT views of one IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-plt-02.s`
Like previous but also loads `foo_addr` from data. Adds data-relocation path for IFUNC resolution.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-reloc-call-01.s`
Single `call foo` where `foo` is IFUNC. Purpose is call relocation behavior for IFUNC without explicit PLT spelling.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-reloc-call-02.s`
Calls `foo@plt` then `foo`. Purpose is ordering/interaction of PLT and non-PLT call relocations to IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-reloc-data.s`
Loads `foo_addr` from data where `foo` is IFUNC. Purpose is data relocation handling for IFUNC symbols.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-reloc-got.s`
Loads IFUNC `foo` via `%got_pcrel_hi`. Purpose is GOT relocation behavior for IFUNC.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-reloc-pcrel.s`
Computes PC-relative address of IFUNC `foo` directly and then loads through a second PC-relative data-style sequence. Purpose is PCREL relocation semantics for IFUNCs.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-seperate-caller-nonplt.s`
Caller-only object referencing externally defined IFUNC `foo` via `%got_pcrel_hi` and `foo_addr` in data. Purpose is separated-definition non-PLT IFUNC handling.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-seperate-caller-pcrel.s`
Caller-only object computing PC-relative address of external `foo`. Purpose is separate-object PCREL IFUNC handling.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-seperate-caller-plt.s`
Caller-only object doing GOT/data address loads and both `call foo` and `call foo@plt` against external IFUNC. Purpose is separated-definition PLT/non-PLT comparison.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/ifunc-seperate-resolver.s`
Defines only `foo_resolver` and IFUNC alias `foo`. Provider object for the three previous caller-only tests.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/j-to-cj.s`
Well-documented relaxation testcase: many `tail fi` calls shrink from 8B to 4B then maybe 2B, allowing a critical `tail target` to become `c.j` only on a second pass. Purpose is second-pass relaxation validation. Study comments; they define expected distances.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/jal-to-cjal.s`
RV32C analogue for `call`/`jal` to `c.jal`, again requiring second-pass shrinkage. Purpose is verifying multi-pass call relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcgp-relax-01.s`
Mixed RISC-V `call`, `%pcrel_hi/%lo`, `%hi/%lo`, and TLS `%tprel_*` access against global `data_g` and TLS `data_t`. Purpose is PC-relative/GP relaxation interactions with normal and TLS relocations.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcgp-relax-02.s`
Two `%pcrel_hi/%lo` address pairs to `data_a` and `data_b` in different sections. Purpose is testing whether GP/PC relaxation considers section placement independently.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-2a.s`
`auipc` to `ll`, then two loads using `%pcrel_lo(.LA0)` and `%pcrel_lo(.LA0+0x4)`. Purpose is legal addend handling on PCREL_LO with nearby offsets.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-2b.s`
Same setup but second load uses `%pcrel_lo(.LA0+0x1000)`, likely outside legal pairing assumptions. Negative/addend-boundary variant.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-3a.s`
64-bit loads using `%pcrel_hi/%lo` and `%got_pcrel_hi/%lo` against `ll` and `ll+4`, with multiple anchor labels. Purpose is addend handling for both direct and GOT PC-relative pairs.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-3b.s`
Single `%got_pcrel_hi(ll+4)` load. Companion boundary case for GOT PCREL with symbol addend.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend-3c.s`
Uses `%got_pcrel_hi(ll)` but `%pcrel_lo(.LA0+0x4)`. Purpose is mismatched/addended LO pairing testcase.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-lo-addend.s`
Two `auipc/addi` address sequences to `tdata`, where `%pcrel_lo` references `.text` and `.text+12`. Purpose is checking PCREL_LO addends across labels rather than exact AUIPC anchors.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-reloc-abs.s`
Defines absolute `sym=0x8000`. Provider side for PC-relative relocation classification against absolute symbols.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-reloc-rel.s`
Defines large `.data` buffer then `sym`, ensuring `sym` is not at section start. Provider for relative-symbol PCREL tests.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pcrel-reloc.s`
`auipc t0,%pcrel_hi(sym)` then `lw t0,%pcrel_lo(_start)(t0)`. Purpose is checking PCREL_LO anchor/reference semantics when the low relocation names `_start` rather than the AUIPC label.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pie-bind-locally-a.s`
PIC `_start` taking address of `_start` with `la`. Purpose is PIE local-binding behavior for a text symbol in code.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pie-bind-locally-b.s`
Data object `q` in `.data.rel` initialized with `_start`. Companion data-relocation side for PIE local binding.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/pr31179.s`
ULEB128 relocation testcase: computes `bar-foo+1`, then uses `R_RISCV_SET_ULEB128` and `SUB_ULEB128` relocs. Purpose is linker support for relocatable ULEB128 expressions.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property-zicfilp-unlabeled.s`
Defines GNU property note with feature bit `CFI_LP_UNLABELED`. Purpose is note merging/interpretation for RISC-V control-flow integrity features.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property-zicfiss.s`
GNU property note with feature bit `CFI_SS`. Companion feature-note testcase.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property1.s`
GNU property note with combined feature bits value `0x3`. Purpose is multi-feature property propagation.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property2.s`
Plain function `foo` with no property note. Used to test merging note-bearing and note-less objects.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property3.s`
Function label `bar` plus property note declaring unlabeled CFI support, but `_start` symbol on another label line. Role is checking property notes don’t depend on canonical function name.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/property4.s`
Like previous but with `CFI_SS` bit. Companion variant.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-data-segment-align.s`
Large number of `lla a0,symbol` in text, rodata symbol set via `.set` with addend, and sizable aligned `.data`. Purpose is ensuring relaxation doesn’t break data-segment alignment/layout.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-max-align-gp.s`
Materializes `gdata` with `%hi/%lo`, calls aligned `func`, and defines `gdata` after padding. Purpose is GP relaxation in presence of maximally aligned functions and data.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-twice-1.s`
PIC object defining weak `foobar_new` and exporting `foobar@@New` via `.symver`. One input of a “relax twice” regression involving symbol versioning and relaxation.

## `sources/binutils-gdb/ld/testsuite/ld-riscv-elf/relax-twice-2.s`
More complex PIC object with string literal, `relaxme`, versioned `foobar_new`/`foobar_old`, and a call to `foobar@plt`. Purpose is multi-pass relaxation after versioned symbol resolution. Study call sites and stack frame sizes.


