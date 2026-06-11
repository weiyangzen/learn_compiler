## `sources/mold/src/passes.cc`
Core link pipeline for normal ELF output. It dispatches target-specialized `mold_main` via `redo_main`, builds synthetic chunks/sections (`create_synthetic_sections`, `create_internal_file`, `add_synthetic_symbols`), drives symbol/liveness/LTO/COMDAT resolution (`resolve_symbols`, `do_lto`, `mark_live_objects`, `check_duplicate_symbols`), constructs/merges/output-orders sections, computes dynamic tables, addresses, file offsets, build IDs, debug side files, and final copying. Heavy dependencies on `Context<E>`, `ObjectFile<E>`, `SharedFile<E>`, `Chunk<E>`, TBB parallelism, ELF metadata helpers, and target traits; integration-wise this is the linker’s phase scheduler. Main risks are phase-order coupling, target-specific conditionals, concurrency on shared symbol state, and subtle ABI/security behavior around RELRO, TLS, thunk/relax interaction, symbol versioning, debug section sorting, and synthetic symbol fixing.

## `sources/mold/src/relocatable.cc`
Implements `-r/--relocatable` as a separate, simplified pipeline because combined-object output differs materially from executable/DSO linking. Key flow is `combine_objects`, which creates merged output sections, relocatable-specific synthetic sections, propagates unresolved undefs with `r_claim_unresolved_symbols`, builds relocation and COMDAT-group sections, assigns file offsets with `r_set_osec_offsets`, and writes the result. It depends on generic section/symtab machinery from `mold.h` but skips runtime-oriented phases; main risk is GNU ld compatibility around COMDAT preservation, relocation index rewriting, and section layout semantics.

## `sources/mold/src/shrink-sections.cc`
Target-gated relaxation support for RISC-V and LoongArch, implementing code shrinking instead of thunk insertion. `shrink_sections` records relocation deltas with `shrink_section`, adjusts defined symbol values via specialized `get_r_delta`, and recomputes executable section sizes; `compute_distance` supplies reachability math while treating absolute symbols conservatively. It integrates late enough that section internals can move without enlarging code; risk is that one-pass relaxation intentionally leaves some secondary opportunities unoptimized and requires precise relocation/symbol shifting to avoid corrupt control flow.

## `sources/mold/src/signal-unix.cc`
Unix signal/error plumbing for user-facing failure handling. `errno_string` serializes `strerror`, `cleanup` removes temporary output, and `install_signal_handler` installs a `sigaction` handler that turns SIGBUS/SIGSEGV on the mmap’d output buffer into a “disk full?” message and, for older OneTBB runtimes, emits a targeted SIGABRT warning. Integration role is process-level robustness around mmap output and unstable libtbb versions; risk is async-signal-safety limits and dependence on global buffer bounds/output temp paths being accurate.

## `sources/mold/src/signal-win32.cc`
Windows equivalent of crash cleanup/reporting. `cleanup` unlinks the temp file, `errno_string` formats `GetLastError`, and a vectored exception handler detects `EXCEPTION_IN_PAGE_ERROR` against the mapped output buffer or stack overflow, prints a short diagnostic, and exits. It integrates with Windows mmap-like paging behavior; main risk is broad process termination with minimal recovery/context and reliance on global output buffer bounds.

## `sources/mold/src/subprocess-unix.cc`
Unix subprocess helpers for latency hiding and `-run`. `fork_child` forks a parent/child pair connected by a pipe so the parent can exit quickly after the child signals readiness via `notify_parent`; `process_run_subcommand` locates `mold-wrapper.so`, sets `LD_PRELOAD`/`MOLD_PATH`, and execs either mold itself or the requested command. Dependencies are POSIX process APIs, filesystem probing, and build-time `MOLD_LIBDIR`; main risks are wrapper discovery failure, environment-sensitive behavior, and Unix-only semantics.

## `sources/mold/src/subprocess-win32.cc`
Windows stubs for the subprocess hooks. `fork_child` and `notify_parent` are no-ops, and `process_run_subcommand` hard-fails because `-run` is Unix-only. Integration-wise this preserves a common template interface across platforms; risk is only feature disparity.

## `sources/mold/src/thunks.cc`
Implements range-extension thunk generation for ARM32/ARM64/PPC targets where direct branch reach is limited. Key pieces are `requires_thunk`, `OutputSection<E>::create_range_extension_thunks`, `remove_redundant_thunks`, and `gather_thunk_addresses`; together they pessimistically place thunk groups, then prune them after final addresses are known, and finally index thunk addresses per symbol for relocation application. It integrates tightly with executable output section sizing and relocation semantics; risks are branch-range math, ISA-mode interworking (ARM/Thumb, PPC TOC/r2 handling), and the two-pass sizing dependency.

## `sources/mold/src/tls.cc`
Architecture-specific TLS address helpers. `get_tp_addr` and `get_dtp_addr` compute the link-time model for thread pointer and dynamic thread pointer placement from a `PT_TLS` program header, with per-ISA biases for x86/SPARC/s390x, ARM/SH4, PPC/m68k, RISC-V, and LoongArch. These helpers feed TLS relaxation and synthetic symbol fixing; risk is pure ABI correctness, since a wrong bias silently breaks runtime TLS access.

## `sources/mold/test/CMakeLists.txt`
CTest/QEMU test registration logic. It normalizes host architecture, detects cross-compilers and `qemu-*`, defines `add_target` to register native and emulated shell tests, and adds special handling for Power10-on-ppc64le. Integration role is matrix expansion across supported architectures; risks are environment-dependent detection (`/proc/cpuinfo`, compiler triple, qemu CPU support) and silent coverage loss when tools are missing.

## `sources/mold/test/abs-error.sh`
Regression for PIE text relocations against an absolute assembler symbol on several non-excluded targets. It expects link failure with a diagnostic telling the user to recompile with `-fPIC`. This covers relocation-policy enforcement; risk is accepting invalid absolute relocations into PIEs.

## `sources/mold/test/absolute-symbols.sh`
Validates runtime behavior when writing through an absolute symbol address. The test defines `foo = 0xa00008`, triggers SIGSEGV on store, and checks the reported fault address. Integration role is absolute-symbol relocation correctness in non-PIE executables; risk is broken absolute relocation encoding or address canonicalization.

## `sources/mold/test/allow-multiple-definition.sh`
Checks duplicate-definition policy toggles. Default link must fail for two `main` definitions, while `-allow-multiple-definition` and `-z,muldefs` must permit linking. This covers command-line compatibility and duplicate-symbol gating.

## `sources/mold/test/ar-alignment.sh`
Exercises archive member parsing when one member has an extra trailing byte. It archives two objects and links through the archive, ensuring member alignment/offset handling is robust. Risk is malformed archive offset math causing skipped or corrupted members.

## `sources/mold/test/arch-aarch64-long-thunk.sh`
AArch64 functional test for long-range branching and section-start-driven layout extremes, including large code model PIE cases. Calls between `.low` and `.high` must still execute in the expected order, implying range-extension thunking or equivalent long-call handling works. It covers address assignment plus thunk integration.

## `sources/mold/test/arch-aarch64-range-extension-thunk-disassembly.sh`
AArch64 disassembly-level check that a thunk symbol like `fn1$thunkN` is emitted when `.low` and `.high` are forced apart. This is targeted structural coverage for thunk naming/presence, complementing runtime tests.

## `sources/mold/test/arch-aarch64-variant-pcs.sh`
Checks AArch64 `variant_pcs` propagation. A shared object built from assembler must expose `[VARIANT_PCS]` in `.dynsym`, and an executable using it must gain an `AARCH64_VARIANT_PCS` dynamic tag. This covers symbol attribute preservation into ELF metadata.

## `sources/mold/test/arch-arm-abs-error.sh`
ARM/Thumb analogue of `abs-error.sh`. It ensures PIE linkage with an absolute symbol reference fails and emits the expected `-fPIC` guidance, covering ARM relocation diagnostics.

## `sources/mold/test/arch-arm-exidx-sentinel.sh`
Validates ARM unwind table sentinel/exidx handling by comparing `_etext` against `readelf --unwind` output ending in `cantunwind`. Integration role is ARM-specific synthetic unwind section correctness.

## `sources/mold/test/arch-arm-range-extension-thunk-disassembly.sh`
ARM disassembly regression for generated thunks between distant `.low`/`.high` sections. It specifically expects the thunk body to contain `bx pc` and `add pc, ip, pc`, so it checks instruction sequence shape, not just existence.

## `sources/mold/test/arch-arm-range-extension-thunk.sh`
Runtime ARM/Thumb interworking and range-extension test at two optimization levels. Distant `.low` and `.high` functions compiled in different ISA modes must still call through correctly, stressing thunk generation and mode switching.

## `sources/mold/test/arch-arm-target1.sh`
Tests ARM `TARGET1` relocation semantics by storing `bar(TARGET1)` in data and verifying it resolves to the correct pointer in a PIE. This is ABI-specific relocation coverage.

## `sources/mold/test/arch-arm-thm-jump19.sh`
Checks Thumb wide conditional branch relocation resolution. An input `beq foo-2` assembled as `beq.w` must resolve to `baz` after linking. This covers Thumb branch retargeting without range corruption.

## `sources/mold/test/arch-arm-thm-jump8.sh`
Same idea as `thm-jump19.sh` but for narrow `beq.n`. It ensures short Thumb branch relocations still retarget correctly when symbol layout changes slightly.

## `sources/mold/test/arch-arm-thumb-interwork.sh`
Runtime check for Thumb-to-ARM function calls. A Thumb `foo` calling an ARM `bar` must print the expected sequence, covering interworking stubs or relocation behavior.

## `sources/mold/test/arch-arm-tlsdesc.sh`
Large ARM TLSDESC regression matrix across ARM/Thumb codegen, relaxed/non-relaxed linking, distant sections, and shared-object use. It verifies both external and static TLS variables resolve correctly under GNU2 TLSDESC. This exercises TLS descriptor relocations, relaxation, and section-distance sensitivity.

## `sources/mold/test/arch-armeb-be32.sh`
Negative test that `-mbe32` is rejected with `be32 is not supported`. It documents unsupported ARM big-endian BE32 mode handling.

## `sources/mold/test/arch-i686-tls-module-base.sh`
i686 test for synthetic `_TLS_MODULE_BASE_` in TLSDESC code. Both executable and shared-object placements must allow fetching a static TLS variable defined in inline assembly plus another TLS variable from C. This covers the synthetic symbol path referenced from `passes.cc`.

## `sources/mold/test/arch-i686-tlsdesc.sh`
i686 TLSDESC smoke/regression test, with relaxed/non-relaxed executable and shared-library cases. It verifies the assembler-coded TLSDESC sequence returns the correct TLS value and thus covers descriptor relocations plus optional relaxation.

## `sources/mold/test/arch-loongarch64-mcmodel-extreme.sh`
Checks LoongArch64 `-mcmodel=extreme` executables still link and run. This is broad coverage for very-large-addressing code sequences.

## `sources/mold/test/arch-loongarch64-relax-call36.sh`
LoongArch call relaxation regression. Without relax, `pcaddu18i`-based long call sequences must remain; with relax, they should shrink to `bl`/`b` when in range while preserving behavior. This maps directly to `shrink-sections.cc` relaxation goals.

## `sources/mold/test/arch-loongarch64-relax-got-load.sh`
Validates GOT-load relaxation on LoongArch64. A GOT-based access to `foo` in PIE may relax to `pcaddi` when close/aligned, but must stay as multi-instruction sequence when sections are forced far apart. It covers distance-sensitive transformation.

## `sources/mold/test/arch-loongarch64-relax-got-load2.sh`
Negative counterpart to the previous test: odd alignment of `foo` must prevent relaxation to `pcaddi`. It ensures relocation relaxers honor alignment constraints, not just range.

## `sources/mold/test/arch-loongarch64-relax-pcala-addi.sh`
Tests `la.pcrel` relaxation per-target distance. Near symbols should become `pcaddi`, while farther symbols keep `pcalau12i`; runtime verifies all returned function pointers still work. This covers selective shrinking within one binary.

## `sources/mold/test/arch-loongarch64-relax-tlsdesc.sh`
LoongArch64 TLSDESC relaxation test with two TLS variables at different offsets. Non-relaxed output should retain full sequences; relaxed output should shrink one access more aggressively than the other. It covers distance/offset-aware TLS descriptor optimization.

## `sources/mold/test/arch-ppc64le-save-restore-gprs.sh`
Sanity check that PPC64LE save/restore helper symbols like `_savegpr0_14` are emitted/discoverable in the output. This maps to `PPC64SaveRestoreSection` and synthetic labels from `passes.cc`.

## `sources/mold/test/arch-riscv64-attributes.sh`
Checks `.riscv.attributes` propagation and merge preference. Linking one object preserves its architecture string; linking two objects with different vendor extension versions should reflect the later/combined stronger attribute set. This covers RISC-V attribute section synthesis.

## `sources/mold/test/arch-riscv64-attributes2.sh`
Ensures removing `.riscv.attributes` from input produces no output section or segment for it. This is negative coverage for attribute-section creation.

## `sources/mold/test/arch-riscv64-global-pointer-dso.sh`
Verifies a DSO-exported `__global_pointer$` does not break a consumer using `la __global_pointer$`. The executable simply runs, covering symbol resolution and any special treatment of the RISC-V global pointer symbol.

## `sources/mold/test/arch-riscv64-global-pointer.sh`
Checks when mold exports synthetic `__global_pointer$`. Executables built with `-fno-PIE` and `-fPIE` must show it in dynamic symbols, while DSOs must not. This directly exercises architecture-specific synthetic-symbol export policy.

## `sources/mold/test/arch-riscv64-obj-compatible.sh`
Negative ABI compatibility test: manually zeroing `e_flags` simulates FP ABI mismatch, and link must fail with the expected message. This protects object compatibility checks before linking.

## `sources/mold/test/arch-riscv64-relax-align.sh`
Ensures RISC-V relaxation/shrinking preserves `.p2align 5` semantics. Two aligned symbols must remain 32-byte aligned and 32 bytes apart after linking, so relaxation must account for alignment padding correctly.

## `sources/mold/test/arch-riscv64-relax-got.sh`
RISC-V GOT-load relaxation regression across several absolute-symbol magnitudes. Executables with and without relax must behave identically, and the relaxed output should contain immediate loads for suitable cases. It exercises constant-folding of GOT indirections.

## `sources/mold/test/arch-riscv64-relax-hi20.sh`
RISC-V `%hi/%lo` relaxation and symbol-size preservation test. Relaxed output should shrink some symbol materializations, changing function symbol sizes in `readelf --syms` while preserving returned values. This directly reflects `shrink-sections.cc` symbol-value updates.

## `sources/mold/test/arch-riscv64-relax-j.sh`
Checks that call sequences can relax to plain `j` on RISC-V, with and without compressed ISA input. Runtime just verifies executability; disassembly asserts the relaxed control transfer form.

## `sources/mold/test/arch-riscv64-reloc-overflow.sh`
Negative test for out-of-range RISC-V call relocation when sections are spaced too far apart. One placement must succeed, the slightly farther one must fail with `R_RISCV_CALL_PLT ... out of range`. This protects overflow diagnostics and distance math.

## `sources/mold/test/arch-riscv64-symbol-size.sh`
Confirms relaxation updates function symbol sizes in the output symtab. Input assembler functions are size 10 bytes; relaxed executable functions should become 8 bytes, matching removed instructions. This is a direct regression guard for shrink bookkeeping.

## `sources/mold/test/arch-riscv64-variant-cc.sh`
Checks propagation of RISC-V `variant_cc`. Shared object dynsym must mark `foo` with `[VARIANT_CC]`, and the executable using it must get `RISCV_VARIANT_CC` in the dynamic section. This is ELF attribute metadata coverage.

## `sources/mold/test/arch-riscv64-weak-undef.sh`
Static-link regression for weak undefined symbols on RISC-V. Taking the address of weak `bar` and printing it must yield `0`, covering unresolved-weak claiming behavior.

## `sources/mold/test/arch-s390x-got.sh`
Checks s390x-specific GOT rule that `GOT[0]` points to `_DYNAMIC`. The executable compares `_DYNAMIC` with a symbol alias to `_GLOBAL_OFFSET_TABLE_`; this covers architecture ABI initialization of GOT contents.

## `sources/mold/test/arch-x86_64-address-equality.sh`
Ensures function-pointer equality works across DSO calls under PIE, even with relaxation enabled/disabled. The assembly returns `&bar`; runtime expects it equals `bar`, which stresses canonical-PLT/address-equality handling.

## `sources/mold/test/arch-x86_64-apx-gotpcrelx.sh`
x86-64 APX regression for `R_X86_64_CODE_4_GOTPCRELX`. When `foo` is local, the load should relax to `lea`; when it comes from a DSO, it should stay `mov`. Uses Intel SDE because APX hardware may be unavailable.

## `sources/mold/test/arch-x86_64-apx-gottpoff.sh`
APX TLS regression for `R_X86_64_CODE_4_GOTTPOFF`. Executables with and without relaxation must correctly read a TLS variable through `%r16`, covering APX register-extended TLS relocation handling.

## `sources/mold/test/arch-x86_64-apx-gottpoff2.sh`
Another APX TLS relocation form, this time `R_X86_64_CODE_6_GOTTPOFF` used in a three-operand add. It verifies mold handles widened APX encodings, not just classic two-operand cases.

## `sources/mold/test/arch-x86_64-apx-tlsdesc.sh`
APX TLSDESC regression across relaxed/non-relaxed executable and DSO cases. Assembler uses `%r16` for the descriptor sequence; runtime must still produce `42`, covering new relocation encodings plus TLS descriptor support.

## `sources/mold/test/arch-x86_64-empty-arg.sh`
Negative parser test: invoking `mold -m elf_x86_64 ''` must report `cannot open :`. This covers empty positional-argument handling rather than silently ignoring it.

## `sources/mold/test/arch-x86_64-empty-mergeable-section.sh`
Regression for empty mergeable sections. Linking an object with an empty `aMS` string section and one with real strings must keep `.rodata.str1.1` flagged as mergeable strings (`AMS`) and not degrade flags. This covers merged-section metadata stability.

## `sources/mold/test/arch-x86_64-emulation-deduction.sh`
Checks that mold can infer x86-64 emulation from an input object when `-m` is omitted. `readelf` on the output must report x86-64; this covers the `redo_main`/target-deduction path.

## `sources/mold/test/arch-x86_64-exception-mcmodel-large.sh`
Smoke test for C++ exceptions under `-mcmodel=large`, optionally static too. It validates relocation/model support for EH tables and landing pads at large addresses.

## `sources/mold/test/arch-x86_64-execstack-if-needed.sh`
Verifies `-z execstack-if-needed` behavior. An object with executable `.note.GNU-stack` should normally produce `GNU_STACK RW`, but with the option it should become `RWE`. This covers stack-note policy.

## `sources/mold/test/arch-x86_64-function-multiversion.sh`
Checks x86-64 function multiversion/ifunc-like C++ member dispatch across a DSO boundary. Runtime just ensures a valid variant runs, covering exported multiversion symbol handling.

## `sources/mold/test/arch-x86_64-gnu-linkonce.sh`
Regression for old-style `.gnu.linkonce` vs COMDAT dedup. Linking a GNU linkonce thunk and a COMDAT text thunk with the same global name should keep the COMDAT/`puts@PLT` definition. This targets section deduplication and symbol resolution ordering.

## `sources/mold/test/arch-x86_64-gnu-retain.sh`
Tests `SHF_GNU_RETAIN` behavior under `-gc-sections`. A retained `.text.foo` must survive GC; the same section without retain must be dropped. This maps to flag stripping/preservation in output section creation.

## `sources/mold/test/arch-x86_64-gotpcrelx.sh`
Stress test that enormous data objects still allow correct x86-64 GOTPCRELX handling. Runtime must succeed despite multi-gigabyte symbol sizes, covering relocation range/math on huge layouts.

## `sources/mold/test/arch-x86_64-ifunc-alias.sh`
Static-link regression where multiversioned `foo` is also stored in a function pointer. `foo()` and `p()` must agree, covering ifunc alias/canonicalization in static outputs.

## `sources/mold/test/arch-x86_64-ifunc-export.sh`
Checks DSO-exported multiversion/ifunc symbols referenced from templates in an executable. It guards against circular-dependency or resolver/export mishandling across shared-library boundaries.

## `sources/mold/test/arch-x86_64-incompatible-libs-linker-script.sh`
Compatibility-search test with linker scripts naming `INPUT(libbar.so)`. A 32-bit consumer with both 32-bit and incompatible 64-bit candidates must still resolve the right library regardless of argument order. This covers search-path filtering through linker scripts.

## `sources/mold/test/arch-x86_64-incompatible-libs-linker-script2.sh`
Similar compatibility test but for relocatable `ld -r` with `INPUT(a.o)` in a linker script and mixed 32/64-bit candidates. The goal is “no crash / picks compatible object,” protecting object-search logic.

## `sources/mold/test/arch-x86_64-incompatible-libs.sh`
Verifies incompatible shared libraries, archives, and even linker-script stubs are skipped with diagnostics during `-m32` linking. Runtime then proves the correct 32-bit library was chosen. This is search/error-reporting coverage.

## `sources/mold/test/arch-x86_64-incompatible-libs2.sh`
Simpler `GROUP(libfoo.so)` variant of the incompatible-library search test. The link must warn about skipping the incompatible 32-bit DSO and still run with the compatible one.

## `sources/mold/test/arch-x86_64-incompatible-obj.sh`
Negative object-file compatibility test: mixing `-m64` and `-m32` objects must fail with a precise architecture mismatch message. This guards early input validation.

## `sources/mold/test/arch-x86_64-init-array-readonly.sh`
Regression for canonicalizing `.init_array` type even when assembler flags differ. A hand-edited read-only `.init_array`-typed section must still participate correctly and execute both initializers, matching `canonicalize_type`/section merging behavior.

## `sources/mold/test/arch-x86_64-init-array.sh`
Checks normal `.init_array`/`.fini_array` ordering. Runtime should print init functions in insertion order and fini functions in reverse execution order, covering section grouping and sorting.

## `sources/mold/test/arch-x86_64-isa-level.sh`
Validates `-z x86-64-v2/v3/v4` note emission. `readelf -n` must show the corresponding ISA-needed properties, covering `.note.gnu.property` synthesis.

## `sources/mold/test/arch-x86_64-large-bss.sh`
Large-code-model BSS spacing test. Two ~3 GiB arrays in separate objects must end up ordered with the expected distance, covering huge-section layout/address arithmetic.

## `sources/mold/test/arch-x86_64-lto-comdat-mixed.sh`
Regression for mixed LTO and regular-object COMDAT ownership. It reproduces the exact case described in `passes.cc`: an LTO COMDAT must not steal ownership from a reachable regular object if that would discard needed members. Passing means the LTO COMDAT fallback logic is correct.

## `sources/mold/test/arch-x86_64-mergeable-records.sh`
Checks mergeable fixed-size record sections with interior-pointer references. Runtime prints substrings derived from offsets into merged records, verifying fragment deduplication preserves relocations and symbol addresses.

## `sources/mold/test/arch-x86_64-mergeable-strings-nonalloc.sh`
Non-ALLOC mergeable-string regression. Two pointers encoded as `.L1-1` and `.L2-1` in `.foo` must resolve correctly after `.bar` string merging, proving mold handles offsets in debug/nonalloc mergeable sections.

## `sources/mold/test/arch-x86_64-mergeable-strings.sh`
ALLOC mergeable-string variant. Runtime uses interior pointers into merged string storage, and `readelf -sW` confirms symbol `foo` still exists, covering merged string fragments and symbol anchoring.

## `sources/mold/test/arch-x86_64-note-property.sh`
Simple x86 note-property synthesis test. An object built with `-fcf-protection=branch` should yield `IBT` in notes, while one built with `-fcf-protection=none` should not. This exercises `NotePropertySection`.

## `sources/mold/test/arch-x86_64-note-property2.sh`
More detailed property merge test across objects and relocatable output. It checks intersection/union semantics for x86 feature, ISA needed, and ISA used notes, including the case where an empty object suppresses some aggregate properties. This is direct coverage for note-property reduction logic.

## `sources/mold/test/arch-x86_64-note.sh`
Covers general NOTE section layout. Multiple alloc note sections with different alignments must appear in a PT_NOTE segment ordered to avoid gaps, while a non-alloc note stays out; this matches `sort_output_sections_regular` commentary.

## `sources/mold/test/arch-x86_64-note2.sh`
Smaller PT_NOTE ordering regression. Three alloc note sections with differing alignments must appear in the segment as `.note.a .note.c .note.b`, confirming the decreasing-alignment sort rule.

## `sources/mold/test/arch-x86_64-plt.sh`
Sanity check that a normal executable calling `printf@PLT` gets both `.got` and `.got.plt`, and runs. This is broad coverage for PLT/GOT section creation.

## `sources/mold/test/arch-x86_64-preinit-array.sh`
Checks `.preinit_array` execution ordering relative to init and fini. Runtime must print `preinit init fini`, covering special array section handling.

## `sources/mold/test/arch-x86_64-relax.sh`
Large x86-64 relaxation regression. Many `foo@gotpcrel(%rip)` loads into different registers should relax to `lea` for a local symbol, and indirect `call`/`jmp` through GOTPCREL should relax to direct transfers. This covers register-encoding breadth and deterministic disassembly.

## `sources/mold/test/arch-x86_64-reloc-overflow.sh`
Negative test for 16-bit relocation overflow against `foo`. Link must fail with `R_X86_64_16 against foo out of range`, covering strict overflow diagnostics.

## `sources/mold/test/arch-x86_64-reloc-zero.sh`
Regression for a literal `jmp 0` relocation in non-PIE linkage. The output simply needs to link, covering handling of zero/absolute branch targets.

## `sources/mold/test/arch-x86_64-reloc.sh`
Broad x86-64 relocation matrix: absolute symbols, GOTPCREL, copy relocations, PLT vs function-address equality, `@SIZE` 32/64, large-model GOTPCREL64, and relocations in non-ALLOC sections. It is a dense integration script for many relocation classes and is useful as a study map for mold’s x86-64 relocation surface.

## `sources/mold/test/arch-x86_64-section-alignment.sh`
Confirms linker preserves high alignment requirements and header alignment. `__ehdr_start`-based ELF header fields and an `aligned(8192)` variable must all satisfy expected moduli, covering section/header offset assignment.

## `sources/mold/test/arch-x86_64-section-name.sh`
Validates section-name coalescing and `-z keep-text-section-prefix`. With the option, `.text.hot.*`, `.text.startup.*`, etc. should keep distinct output sections; without it they should fold back into generic stems. This directly exercises `get_output_name`.

## `sources/mold/test/arch-x86_64-tbss-only.sh`
Checks TLS segment layout when TBSS is present alongside a large aligned regular data section. `readelf` must show matching file/memory skew for the TLS segment, covering TBSS overlap logic in address assignment.

## `sources/mold/test/arch-x86_64-tls-gd-mcmodel-large.sh`
Large-model x86-64 TLS GD/LD test across executable and DSO-provided TLS variables, with relaxed and non-relaxed links. It validates that classic TLS access models still work under large addressing constraints.

## `sources/mold/test/arch-x86_64-tls-gd-to-ie.sh`
Checks TLS model relaxation from global-dynamic to initial-exec where allowed. Shared objects built normally, with `-no-relax`, and with `-z nodlopen` must all behave correctly, covering policy-dependent TLS optimization.

## `sources/mold/test/arch-x86_64-tls-large-tbss.sh`
Regression for large `.tbss` plus `.tcommon`. Runtime writes/reads near the end of the TLS object and expects zeroed neighbors, covering TBSS size/layout and zero-initialization.

## `sources/mold/test/arch-x86_64-tls-ld-mcmodel-large.sh`
Large-model local-dynamic TLS access smoke test. Addresses of external and internal TLS vars obtained through LD model must behave correctly with and without relaxation.

## `sources/mold/test/arch-x86_64-tls-module-base.sh`
x86-64 test for synthetic `_TLS_MODULE_BASE_` through TLSDESC. Both executable and shared-library forms must allow fetching a TLS variable located in assembly-defined `.tdata`, matching the synthetic symbol machinery in `passes.cc`.

## `sources/mold/test/arch-x86_64-tlsdesc.sh`
Standard x86-64 TLSDESC regression matrix, parallel to the i686 and ARM versions. Relaxed and non-relaxed executable/DSO links must all return the expected TLS value.

## `sources/mold/test/arch-x86_64-unique.sh`
Covers `-unique='*foo*'` section-splitting. Matching `.data.foo.*` sections stay distinct while nonmatching `.data.bar.*` merge into generic `.data`. This exercises section grouping overrides.

## `sources/mold/test/arch-x86_64-warn-execstack.sh`
Diagnostic test for executable stack requirements. Linking an object with executable `.note.GNU-stack` should print a warning about executable stack or possible segfault risk.

## `sources/mold/test/arch-x86_64-warn-shared-textrel.sh`
Checks warning paths when creating a shared object with text relocations. Expected diagnostics include both the offending relocation in a read-only section and the final `DT_TEXTREL` warning.

## `sources/mold/test/arch-x86_64-warn-textrel.sh`
Executable/PIE counterpart to the previous test. It ensures `-Wl,-warn-textrel` produces the same two classes of warnings for a PIE.

## `sources/mold/test/arch-x86_64-z-dynamic-undefined-weak.sh`
Negative test for `-z dynamic-undefined-weak` on a non-PIE executable. Taking the address of weak undefined `foo` should fail because a copy relocation cannot be created, covering the special-case logic explained in `claim_unresolved_symbols`.

## `sources/mold/test/arch-x86_64-z-ibt.sh`
Verifies `-z ibt` note emission independent of input content. Default output must not show `SHSTK`; with `-z ibt`, notes must include `IBT`.

## `sources/mold/test/arch-x86_64-z-ibtplt.sh`
Smoke test for `-z ibtplt` on both DSO and executable. The program must run normally, covering CET-compatible PLT generation.

## `sources/mold/test/arch-x86_64-z-rewrite-endbr.sh`
Checks `-z rewrite-endbr` when functions are in separate sections. Non-address-taken functions `foo` and `bar` should have `endbr64` rewritten to `nop`, while `main` remains unchanged. This ties back to address-significance analysis.

## `sources/mold/test/arch-x86_64-z-rewrite-endbr2.sh`
Same rewrite-endbr regression but with functions sharing a section (`-fno-function-sections`). It ensures the optimization still works without per-function section granularity.

## `sources/mold/test/arch-x86_64-z-rewrite-endbr3.sh`
Runtime validation of rewritten ENDBR under Intel SDE CET emulation. The binary linked with `-z rewrite-endbr` must still execute under CET enforcement, so the rewrite must preserve required entry points.

## `sources/mold/test/arch-x86_64-z-shstk.sh`
Checks `-z shstk` note emission. Default output must not show `SHSTK`; enabling the option must add it. This is another note-property synthesis regression.

## `sources/mold/test/arch-x86_64-z-text.sh`
PIE textrel smoke test. Runtime should still succeed, and `readelf --dynamic` must show `TEXTREL` flags. It covers textrel marking rather than rejection.

## `sources/mold/test/as-needed-dso.sh`
Simple `--as-needed` DSO pruning test. `libbar.so` depends on `libfoo.so`; the final executable should record `libbar` but not `libfoo`, because `libfoo` is only needed transitively. This covers reachability-based DSO retention.

## `sources/mold/test/as-needed-dso2.sh`
Longer transitive-as-needed scenario across `libfoo`, `libbar`, and `libbaz`. Only the directly needed `libbaz` should remain in `DT_NEEDED`, proving unreferenced intermediates are pruned.

## `sources/mold/test/as-needed-weak.sh`
As-needed behavior with weak undefined references. `libfoo.so` satisfies weak `fn1` and must still be kept, while unrelated `libbar.so` should be dropped when `--as-needed` is active. This maps to unresolved-weak import behavior.

## `sources/mold/test/as-needed.sh`
Baseline test for `--as-needed` versus `--no-as-needed` on two explicit DSOs, only one of which satisfies a reference. It is the simplest coverage of DSO retention policy.

## `sources/mold/test/audit.sh`
Checks `--audit` accumulation into dynamic tags. No option means no audit entry; multiple `--audit` flags must join with `:`. This aligns with `add_dynamic_strings`.

## `sources/mold/test/auxiliary.sh`
Tests `-auxiliary`/`-f` handling for shared objects. The produced DSO must carry `Auxiliary library` entries, using these options without `-shared` must fail, and `-fuse-ld` must be ignored. This covers option parsing and dynamic tag emission.

## `sources/mold/test/bno-symbolic.sh`
Regression for `-Bsymbolic` followed by `-Bno-symbolic`. The latter must restore interposable behavior so the executable’s `foo` and `bar` override DSO-local accesses. This validates stateful option precedence.

## `sources/mold/test/bsymbolic-functions.sh`
Checks `-Bsymbolic-functions`. Function references inside the DSO should bind locally (`bar == bar()` false from the executable’s perspective), while data references like `foo` remain interposable. This matches `is_protected`’s function-only mode.

## `sources/mold/test/bsymbolic-non-weak-functions.sh`
Covers `-Bsymbolic-non-weak-functions`. Non-weak functions/data should bind locally while weak ones remain interposable; runtime values distinguish those cases. This is targeted coverage of one `Bsymbolic` mode.

## `sources/mold/test/bsymbolic-non-weak.sh`
Covers `-Bsymbolic-non-weak`, which applies non-weak local binding to both data and functions. Runtime differences between `foo`, `bar`, and weak `baz` validate the policy.

## `sources/mold/test/bsymbolic.sh`
Baseline `-Bsymbolic` test: a DSO’s internal `foo` reference should resolve to its own definition, not the executable’s override. This covers default local-binding behavior for all symbols.

## `sources/mold/test/build-id.sh`
Build-ID option coverage. It checks default/hash lengths, UUIDv4 formatting, explicit hex value handling, and aliases like `md5`, `sha1`, `sha256`, and `fast`. This corresponds to `write_build_id`.

## `sources/mold/test/canonical-plt.sh`
Tests canonical PLT/function-address equality across a DSO and an object file. `foo == foo()`, `bar == bar()`, and `bar == baz()` must all hold, covering canonical PLT emission and exported callable addresses.

## `sources/mold/test/cmdline.sh`
Simple negative tests for unknown option spelling. Inputs like `-zfoo`, `-z foo`, and bogus long/short options must all report `unknown command line option`. This guards parser diagnostics.

## `sources/mold/test/color-diagnostics.sh`
Checks `--color-diagnostics` modes. `always` must emit ANSI escapes, `never` must not, and `auto`/bare option must behave consistently for the test environment. This is pure UI/diagnostic coverage.

## `sources/mold/test/comment.sh`
Verifies the output contains a merged `.comment` section mentioning mold and retaining merge/string flags. This ties directly to `.comment` creation in `create_synthetic_sections`.

## `sources/mold/test/common-archive.sh`
Exercises archive extraction with common symbols, strong definitions, and weak functions. Different archive compositions should yield different pulled members and runtime outputs, covering common-symbol resolution plus archive liveness.

## `sources/mold/test/common-ref.sh`
Checks that a common symbol reference can cause the right archive member to be selected transitively so `bar = 5` is resolved. This covers common-symbol driven archive extraction.

## `sources/mold/test/common-symbols.sh`
Baseline common-symbol merging test. Two objects define `foo`, `bar`, and `baz` in common/strong forms; runtime values and a `.common` NOBITS output section verify conversion of common symbols into storage.

## `sources/mold/test/common.inc`
Shared shell harness for all tests. It normalizes `MACHINE`, selects native vs cross tools/QEMU, sets `tlsdesc_opt`, defines helpers like `skip`, `not`, `supports_ifunc`, `supports_tlsdesc`, and establishes strict `ERR/EXIT` traps. Integration-wise this is the real test framework contract; risk is environment assumptions (tool names, `/usr/$TRIPLE`, QEMU naming) affecting apparent test failures.

## `sources/mold/test/compress-debug-sections-zlib-level.sh`
Checks zlib debug compression level handling. Level 0 should yield a larger executable than level 9, both should mark `.debug_info` compressed, and invalid levels must fail with clear diagnostics. This maps to `compress_debug_sections` option validation.

## `sources/mold/test/compress-debug-sections-zstd-level.sh`
Equivalent level-range coverage for zstd. Valid levels 1 and 22 must work, while 0 and 23 must be rejected with explicit messages.

## `sources/mold/test/compress-debug-sections-zstd.sh`
End-to-end zstd debug compression smoke test. It dumps `.debug_info`, strips the ELF compression header, and verifies `zstdcat` can decompress the payload. This checks on-disk format compatibility, not just section flags.

## `sources/mold/test/compress-debug-sections.sh`
Basic compressed-debug-sections test for zlib. `readelf -WS` must show compressed `.debug_info` and merged/compressed `.debug_str`, covering debug-section replacement and merged-section handling.

## `sources/mold/test/compressed-debug-info.sh`
Regression for already-compressed input DWARF (`-gz=zlib`). Linking two such objects must produce valid debug info (`dwarfdump` succeeds) and still contain `.debug_info`. This covers input decompression/re-emission paths.

## `sources/mold/test/copyrel-alignment.sh`
Checks copy-relocation section alignment matches source symbol alignment (8/32/256). Each executable must run, and `.copyrel*` section alignment must reflect the imported variable’s needs. This is copyrel layout correctness.

## `sources/mold/test/copyrel-norelro.sh`
Ensures read-only imported data from a RELRO section goes to `.copyrel.rel.ro` under `-z relro` but not under `-z norelro`. This maps directly to the `scan_relocations` choice between `copyrel` and `copyrel_relro`.

## `sources/mold/test/copyrel-protected.sh`
Negative test that protected symbols cannot get copy relocations. Linking a non-PIE executable against a protected `foo` in a DSO must fail with the expected message, protecting ABI semantics.

## `sources/mold/test/copyrel-relro.sh`
Runtime test that `const` imported data copyrel becomes read-only while ordinary imported data stays writable. A SIGSEGV on writing `readonly` confirms RELRO placement is effective.

## `sources/mold/test/copyrel-relro2.sh`
Variant of the previous test using an explicit `.data.rel.ro` section instead of `const`. It covers section-based readonly detection in DSOs.

## `sources/mold/test/copyrel.sh`
Baseline copy relocation and alias test. The executable sees `foo`, alias `bar`, and address equality through `get_bar()`, verifying copy relocation plus alias handling work together.

## `sources/mold/test/crel.sh`
Smoke test for experimental CREL relocations on supported RELA targets using Clang’s assembler option. The binary must link and run, covering parser/backend support for compact relocation format.
