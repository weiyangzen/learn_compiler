## `sources/binutils-gdb/gold/testsuite/relro_test_main.cc`
- Purpose: minimal runtime check for the `-z relro` test; `main()` asserts `t1()` and `t2()` succeed.
- Symbols/deps: external `t1`, `t2`, `<cassert>`. Integration: executable-side harness for other test objects. Risk/study: no diagnostics beyond abort-on-assert; behavior depends entirely on linked helpers.

## `sources/binutils-gdb/gold/testsuite/retain.sh`
- Purpose: post-link oracle for `SHF_GNU_RETAIN` behavior. `check()` counts regex matches in `retain_*.out`, and the script also rejects any surviving `discard` symbol text.
- Deps/role: uses `$EGREP`, `grep`, `wc`; validates symbol retention, GC, and retained array dynamic tags. Risk/study: regexes assume exact `nm`/dump formatting, so tool-output drift can break the test.

## `sources/binutils-gdb/gold/testsuite/retain_1.s`
- Purpose: assembler fixture mixing discardable and retained sections via section flag `R` (`SHF_GNU_RETAIN`), plus `_start`.
- Symbols/config: globals like `retain0/1/2`, locals like `lsretain*`, discarded peers `discard*`, and retained code `fnretain1`. Integration: linked then inspected by `retain.sh`. Risk/study: relies on exact section flags/order and symbol type letters from downstream tools.

## `sources/binutils-gdb/gold/testsuite/retain_2.s`
- Purpose: fixture for retained `.preinit_array`, `.init_array`, and `.fini_array` sections, with and without `R`.
- Symbols/config: `%preinit_array`, `%init_array`, `%fini_array` section types, `_start`. Integration: checks that retained array sections produce expected dynamic entries. Risk/study: architecture-specific `.dc.a` width and array-section semantics matter.

## `sources/binutils-gdb/gold/testsuite/retain_symbols_file_test.sh`
- Purpose: validates `-retain-symbols-file` filtering by checking required and forbidden names in `retain_symbols_file_test.stdout`.
- Deps/role: plain `grep` over `nm` output. Risk/study: demangled-name matching is intentionally exact (`t1` present, `t1()` absent), so tool formatting is part of the contract.

## `sources/binutils-gdb/gold/testsuite/script_test_1.h`
- Purpose: shared declarations for linker-script symbol-value tests.
- Symbols/deps: `check_int(intptr_t, intptr_t)`, `check_ptr(int*, int*)`, `<stdint.h>`. Integration: separates assertion helpers from test cases. Risk/study: uses `intptr_t` because the test compares symbol addresses numerically.

## `sources/binutils-gdb/gold/testsuite/script_test_10.s`
- Purpose: input object with custom alloc sections `.sec0/.sec1/.sec2/.secz/.sec3` in non-sorted declaration order.
- Symbols/config: section payloads encode recognizable words except empty `.secz`. Integration: consumed by a linker-script section-order test. Risk/study: section names, not symbol names, are the actual test surface.

## `sources/binutils-gdb/gold/testsuite/script_test_10.sh`
- Purpose: checks final section ordering in `script_test_10.stdout`.
- Deps/role: `grep -q` against numbered section-header lines; validates `.text`, `.sec*`, `.data`, `.bss` placement. Risk/study: depends on stable numbering and readelf/objdump formatting.

## `sources/binutils-gdb/gold/testsuite/script_test_11.h`
- Purpose: tiny interface for a pointer-equality helper used by linker-defined section boundary tests.
- Symbols/deps: `ptr_equal(char*, char*)`. Integration: split across two C files to force an external call. Risk/study: avoids direct pointer comparison optimization concerns inside one TU.

## `sources/binutils-gdb/gold/testsuite/script_test_11a.c`
- Purpose: tests linker-defined `__foo_start/__foo_end` against a variable placed in `.foo`.
- Symbols/config: `buffer1/2` marked `used`, `foo` in section `.foo`, extern linker symbols `__foo_start/__foo_end`. Role: runtime verifier for section-boundary symbol generation. Risk/study: pointer subtraction is in bytes because symbols are `char`.

## `sources/binutils-gdb/gold/testsuite/script_test_11b.c`
- Purpose: out-of-line pointer comparator for `script_test_11a.c`.
- Symbols/deps: `ptr_equal`. Integration: forces a real cross-file reference during link. Risk/study: trivial logic; test interest is linkage, not computation.

## `sources/binutils-gdb/gold/testsuite/script_test_12a.c`
- Purpose: runtime validator for linker-script input-section ordering differences between `*(.x1) *(.x2) *(.x3)` and `*(.x1 .x2 .x3)`.
- Symbols/config: linker-provided `test_array_start/end`, absolute symbol `interleaved`, sectioned arrays `a1..a4`. Role: detects monotonic ordering using masked element values. Risk/study: assumes scripts set `interleaved` to `1` or another distinguishable address-like value.

## `sources/binutils-gdb/gold/testsuite/script_test_12b.c`
- Purpose: companion input sections `.x1`..`.x4` with different values to expose ordering.
- Symbols/config: arrays `b1..b4` in named sections. Integration: paired with `script_test_12a.c` so link order becomes observable at runtime. Risk/study: values are chosen so interleaved vs grouped ordering can be distinguished by masks.

## `sources/binutils-gdb/gold/testsuite/script_test_13.c`
- Purpose: minimal relocation producer: global pointer `pa` initialized to external `a`.
- Symbols/deps: `extern int a; int* pa = &a;`. Integration: forces internally created dynamic relocation sections for ordering tests. Risk/study: test value is the relocation, not runtime behavior.

## `sources/binutils-gdb/gold/testsuite/script_test_13.sh`
- Purpose: checks that internally created relocation section `.rel.dyn`/`.rela.dyn` lands at address `0x10000`.
- Deps/role: grep with ERE over `script_test_13.stdout`. Risk/study: tolerant to REL vs RELA, but still tied to exact output layout.

## `sources/binutils-gdb/gold/testsuite/script_test_14.s`
- Purpose: fixture for `SORT_BY_INIT_PRIORITY` semantics over `.init_array`, `.fini_array`, `.ctors`, `.dtors`, and a control section `.sec`.
- Symbols/config: byte payloads encode expected sorted order; suffixes include `101`, `103`, `0103`, and bare names. Role: lets dump output show actual concatenation order. Risk/study: reserved-name rules differ across section families, which is exactly what the test exercises.

## `sources/binutils-gdb/gold/testsuite/script_test_14.sh`
- Purpose: verifies per-section byte order after `SORT_BY_INIT_PRIORITY`.
- Deps/role: extracts “Contents of section …” with `fgrep -A1`, then regex-matches expected hex strings. Risk/study: highly format-sensitive; comments document the ordering rules under test.

## `sources/binutils-gdb/gold/testsuite/script_test_15.c`
- Purpose: data-layout fixture for `.data`, custom `.data.extra`, and zero-initialized `zeroes`.
- Symbols/config: `data`, `extra` in `.data.extra`, `zeroes[1024]`, trivial `main`. Role: linked under different scripts to test `.bss` placement in segments/file image. Risk/study: `zeroes` must remain large enough to make `.bss` placement visible.

## `sources/binutils-gdb/gold/testsuite/script_test_15a.sh`
- Purpose: checks `.bss` placed at end of RW segment and omitted from file image.
- Deps/role: matches `LOAD` mem/filesz difference and section-to-segment ordering. Risk/study: regexes intentionally abstract addresses but still rely on phdr dump format.

## `sources/binutils-gdb/gold/testsuite/script_test_15b.sh`
- Purpose: checks `.bss` placed in middle of RW segment and therefore included in file image.
- Deps/role: expects equal-ish file/mem sizes and `.bss .data .data.extra` ordering. Risk/study: verifies nuanced ELF segment construction, not section headers alone.

## `sources/binutils-gdb/gold/testsuite/script_test_15c.sh`
- Purpose: checks orphan `.bss` is pushed to segment end and excluded from file image.
- Deps/role: same pattern style as `15a`, but for orphan-placement behavior. Risk/study: orphan handling is linker-policy sensitive, so this guards gold-specific behavior.

## `sources/binutils-gdb/gold/testsuite/script_test_1a.cc`
- Purpose: runtime check that linker-script-assigned symbols evaluate to expected constants, expressions, and symbol-relative addresses.
- Symbols/config: external aligned chars `a..g`, globals `sym`, `common_sym`, helpers `check_int/check_ptr`. Role: validates linker expression evaluation including references to common symbols. Risk/study: uses `reinterpret_cast<intptr_t>` heavily; depends on script-defined symbol meanings.

## `sources/binutils-gdb/gold/testsuite/script_test_1b.cc`
- Purpose: assertion helper implementations for script test 1.
- Symbols/deps: `check_int`, `check_ptr`, `<cassert>`. Integration: keeps failures as simple process aborts. Risk/study: no recovery/reporting; one mismatch ends the test immediately.

## `sources/binutils-gdb/gold/testsuite/script_test_2.cc`
- Purpose: comprehensive runtime verifier for linker script `SECTIONS` features: absolute placement, `SUBALIGN`, symbol definitions, explicit data bytes, and `FILL`.
- Symbols/config: many linker-defined boundaries like `start_test_area`, `start_data`, `start_fill`, `test_addr_alias`; uses `strcmp`, `memcmp`, and integer-address assertions. Role: high-value integration test for output layout semantics. Risk/study: endian-tolerant only for one 15-byte data blob; exact addresses and fills are hard-coded.

## `sources/binutils-gdb/gold/testsuite/script_test_2a.cc`
- Purpose: provides one `.gold_test` input section string, `"test aa"`.
- Symbols/config: `script_test_string_a` in section `.gold_test`. Integration: order relative to `2b` is part of the `SUBALIGN`/grouping test. Risk/study: content is intentionally short and unique for direct `strcmp` in the main test.

## `sources/binutils-gdb/gold/testsuite/script_test_2b.cc`
- Purpose: companion `.gold_test` input section string, `"test bb"`.
- Symbols/config: `script_test_string_b` in section `.gold_test`. Integration: paired ordering with `2a` reveals linker-script section concatenation behavior. Risk/study: filename comment typo is harmless.

## `sources/binutils-gdb/gold/testsuite/script_test_3.sh`
- Purpose: validates `PHDRS` handling by checking segment counts, `.interp` size matching `PT_INTERP`, and presence of a large-alignment `PT_LOAD`.
- Deps/role: uses `grep`, `fgrep`, `sed`, `awk`, shell loop. Risk/study: fairly robust for formatting, but still assumes objdump-like field positions.

## `sources/binutils-gdb/gold/testsuite/script_test_4.sh`
- Purpose: verifies a script that starts a program at an unaligned address still places `.interp` at `0x10000400`.
- Deps/role: single regex over section listing. Risk/study: narrow, but directly guards load-address computation.

## `sources/binutils-gdb/gold/testsuite/script_test_5.cc`
- Purpose: tests that `.text.foo` is not auto-renamed into `.text` when a linker script with `SECTIONS` is present.
- Symbols/config: `t1()` explicitly placed in `.text.foo`, simple `main`. Role: produces the uncovered input section that the script test inspects. Risk/study: runtime is trivial; the real oracle is section naming.

## `sources/binutils-gdb/gold/testsuite/script_test_5.sh`
- Purpose: checks exactly one `.text` and one `.text.foo` output section exist.
- Deps/role: counts matches in `script_test_5.stdout`. Risk/study: simple but sensitive to how tool output renders section names with spaces.

## `sources/binutils-gdb/gold/testsuite/script_test_6.sh`
- Purpose: validates `-Ttext`, `-Tdata`, and `-Tbss` overrides when a script is also in play.
- Deps/role: regexes expected VMAs for `.text`, `.data`, `.bss`. Risk/study: this is about command-line precedence over script defaults.

## `sources/binutils-gdb/gold/testsuite/script_test_7.sh`
- Purpose: validates `SEGMENT_START` expressions in a script without explicit `-T*` overrides.
- Deps/role: checks expected `.interp`, `.data`, `.bss` addresses. Risk/study: `.bss` regex allows low bits to vary, indicating only segment base matters.

## `sources/binutils-gdb/gold/testsuite/script_test_8.sh`
- Purpose: validates `SEGMENT_START` expressions when combined with `-Ttext/-Tdata/-Tbss`.
- Deps/role: expected addresses shift to `0x2000...` ranges. Risk/study: complementary to `script_test_7.sh`; together they document precedence rules.

## `sources/binutils-gdb/gold/testsuite/script_test_9.cc`
- Purpose: minimal executable used for a segment-placement script test.
- Symbols/config: trivial `main`. Integration: allows the linker script to determine section/segment structure without source noise. Risk/study: no runtime oracle; only link layout matters.

## `sources/binutils-gdb/gold/testsuite/script_test_9.sh`
- Purpose: checks `.init` and `.text` land in the same RX segment and `.data` in a separate RW segment.
- Deps/role: matches `LOAD` permissions and section-to-segment mapping indices. Risk/study: depends on readelf-like “00/01” mapping numbering.

## `sources/binutils-gdb/gold/testsuite/searched_file_test.cc`
- Purpose: executable-side test for searched file / `-R` style workflow; exits with value from `zero_from_lib`.
- Symbols/deps: `extern int zero_from_lib`, `exit`. Integration: confirms linked object/library search found the expected definition. Risk/study: uses process exit status as oracle, so any nonzero is failure.

## `sources/binutils-gdb/gold/testsuite/searched_file_test_lib.cc`
- Purpose: defines `zero_from_lib = 0` for searched-file test.
- Symbols/config: one global variable. Integration: intentionally minimal provider object. Risk/study: none beyond ensuring symbol name matches exactly.

## `sources/binutils-gdb/gold/testsuite/section_sorting_name.cc`
- Purpose: creates many `.text.*`, `.data.*`, and `.bss.*` sections to test `--sort-section=name`.
- Symbols/config: functions in `.text.hot*` and `.text.sorted.*`, variables in `.data.000*` and `.bss.000*`, trivial `main`. Role: symbol addresses after link encode sort order. Risk/study: relies on stable compiler emission of section names and externally visible symbols.

## `sources/binutils-gdb/gold/testsuite/section_sorting_name.sh`
- Purpose: order-check oracle for `--sort-section=name`.
- Deps/role: `awk` ensures symbol `A` appears before symbol `B` in dump output, across `.text`, `.data`, `.bss`. Risk/study: only relative order matters; addresses need not be parsed numerically.

## `sources/binutils-gdb/gold/testsuite/split_i386.sh`
- Purpose: validates i386 split-stack fixups and diagnostics by pattern-matching disassembly/error output.
- Deps/role: `$EGREP` against transformed outputs; checks insertion of `__morestack`, `__morestack_non_split`, stack adjustments, failure diagnostics, and “cannot mix”. Risk/study: tightly coupled to exact instruction selection and disassembler syntax.

## `sources/binutils-gdb/gold/testsuite/split_i386_1.s`
- Purpose: i386 split-stack input with two split-stack functions calling each other.
- Symbols/config: `fn1`, `fn2`, `.note.GNU-split-stack`, stack checks against `%gs:0x30`. Role: baseline case where linker may adjust calls but keep split-stack flow. Risk/study: exact prologue shape matters for pattern recognizer.

## `sources/binutils-gdb/gold/testsuite/split_i386_2.s`
- Purpose: split-stack callers that invoke non-split `fn3`.
- Symbols/config: `fn1`, `fn2`, split-stack note only in this file. Role: linker should convert call path to `__morestack_non_split`. Risk/study: depends on pairing with `split_i386_n.s`.

## `sources/binutils-gdb/gold/testsuite/split_i386_3.s`
- Purpose: negative case for adjustment failure detection.
- Symbols/config: frame-pointer prologue/epilogue around split-stack sequence. Role: constructed so linker’s matcher should fail. Risk/study: failure text is part of expected behavior.

## `sources/binutils-gdb/gold/testsuite/split_i386_4.s`
- Purpose: same as `3.s`, but adds `.note.GNU-no-split-stack` to permit otherwise failing adjustment.
- Symbols/config: split-stack plus no-split-stack notes. Role: tests override/escape hatch behavior. Risk/study: validates note precedence more than code generation.

## `sources/binutils-gdb/gold/testsuite/split_i386_n.s`
- Purpose: non-split callee `fn3` for i386 split-stack tests.
- Symbols/config: simple `ret`, only `.note.GNU-stack`. Integration: distinguishes split vs non-split linkage paths. Risk/study: intentionally tiny to isolate linker transformation.

## `sources/binutils-gdb/gold/testsuite/split_s390.sh`
- Purpose: large oracle for s390/s390x split-stack transformations across unconditional/conditional calls, add-immediate variants, non-split callees, matcher failures, and mixed-mode rejection.
- Deps/role: many regex checks against disassembly and diagnostics. Risk/study: architecture/disassembler-string sensitive; comments map each output to a specific fixture.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_a1.s`
- Purpose: s390 adjustment-failure fixture with stack frame and direct `__morestack`/`fn2` calls.
- Symbols/config: CFI directives, `stm/lm`, `ahi` frame adjustment, split-stack note. Role: linker matcher should reject/diagnose. Risk/study: unwind annotations are present but not the test target.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_a2.s`
- Purpose: permitted-adjustment counterpart to `a1`, adding `.note.GNU-no-split-stack`.
- Symbols/config: same body plus no-split note. Role: checks that failure can be suppressed/accepted. Risk/study: note semantics are the actual contract.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_n1.s`
- Purpose: no-stack-frame case loading a function address with `larl`.
- Symbols/config: `fn1` loads `fn2` into `%r2`, split-stack note. Role: tests non-call code paths are left sensible. Risk/study: expected output just confirms `larl` survives.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_n2.s`
- Purpose: short sibling-call case meant to fail matcher logic.
- Symbols/config: `j fn2` in split-stack function. Role: ensures linker reports unsupported transformation. Risk/study: negative regression test for too-aggressive rewriting.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z1.s`
- Purpose: z/Architecture unconditional split-stack call pattern using descriptor data in `.rodata`.
- Symbols/config: `larl %r1,.L1`, `jg __morestack`, payload words including size and continuation offset. Role: exercises thunk data rewriting. Risk/study: magic constants are expected transformed stack requirements.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z2.s`
- Purpose: zarch conditional call, no add-immediate.
- Symbols/config: `ear`, compare against thread control, descriptor `.L1` with `0x100`. Role: validates conditional branch rewrite form (`jgl` vs `jg`). Risk/study: exact register/thread-block offsets are ABI-specific.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z3.s`
- Purpose: zarch conditional call with `ahi`-based extra stack demand.
- Symbols/config: descriptor constant `0x1000`. Role: checks linker computes adjusted requirement and preserves branch form. Risk/study: stack-growth arithmetic is the thing under test.

## `sources/binutils-gdb/gold/testsuite/split_s390_1_z4.s`
- Purpose: zarch conditional call with large `alfi` immediate.
- Symbols/config: descriptor constant `0x100000`. Role: covers large-stack requirement encoding. Risk/study: complements `z3` by forcing different instruction classes.

## `sources/binutils-gdb/gold/testsuite/split_s390_2_ns.s`
- Purpose: non-split callee `fn2` for s390 tests.
- Symbols/config: plain return, no split note. Role: drives `__morestack_non_split` style transformations in callers. Risk/study: minimal provider.

## `sources/binutils-gdb/gold/testsuite/split_s390_2_s.s`
- Purpose: split-stack callee `fn2` for s390 tests.
- Symbols/config: plain return plus split-stack note. Role: paired control case versus `2_ns.s`. Risk/study: only the ELF note differentiates behavior.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_a1.s`
- Purpose: s390x adjustment-failure fixture analogous to s390 `a1`.
- Symbols/config: 64-bit save/restore (`stmg/lmg`), `aghi`, split-stack note. Role: matcher-failure test on 64-bit ABI. Risk/study: same semantics, different instruction widths/register save layout.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_a2.s`
- Purpose: s390x permitted-adjustment counterpart with no-split note.
- Symbols/config: same body plus `.note.GNU-no-split-stack`. Role: verifies opt-out path on s390x. Risk/study: note precedence again.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_n1.s`
- Purpose: no-frame, address-load test for s390x.
- Symbols/config: `larl %r2, fn2`, split-stack note. Role: output should remain a simple address materialization. Risk/study: ensures linker does not over-transform non-call patterns.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_n2.s`
- Purpose: short sibcall matcher-failure case for s390x.
- Symbols/config: `j fn2`, split-stack note. Role: negative test for unsupported optimization. Risk/study: paired with shell expectations for “failed to match”.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z1.s`
- Purpose: s390x unconditional split-stack descriptor-call case.
- Symbols/config: `.quad` descriptor values, `jg __morestack`, 64-bit frame setup. Role: checks 64-bit descriptor rewriting and continuation offsets. Risk/study: descriptor layout is ABI/toolchain-specific.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z2.s`
- Purpose: s390x conditional split-stack call without added stack delta.
- Symbols/config: builds 64-bit TCB pointer from `ear/sllg/ear`, compares with stack, descriptor `0x100`. Role: branch-form conversion test. Risk/study: sensitive to low-level ABI thread-pointer access.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z3.s`
- Purpose: s390x conditional split-stack call with `aghi` added demand.
- Symbols/config: descriptor `0x1000`. Role: tests arithmetic pattern recognition. Risk/study: ensures 64-bit add-immediate path is handled.

## `sources/binutils-gdb/gold/testsuite/split_s390x_1_z4.s`
- Purpose: s390x conditional split-stack call with large `algfi` immediate.
- Symbols/config: descriptor `0x100000`. Role: large-demand coverage on 64-bit. Risk/study: complements `z3` for instruction-variant coverage.

## `sources/binutils-gdb/gold/testsuite/split_s390x_2_ns.s`
- Purpose: non-split `fn2` callee for s390x tests.
- Symbols/config: simple return, no split note. Role: used to trigger non-split-call adaptation. Risk/study: none beyond symbol presence.

## `sources/binutils-gdb/gold/testsuite/split_s390x_2_s.s`
- Purpose: split-stack `fn2` callee for s390x tests.
- Symbols/config: simple return plus split-stack note. Role: control variant for caller adaptation. Risk/study: test hinges on note, not body.

## `sources/binutils-gdb/gold/testsuite/split_x32.sh`
- Purpose: validates x32 split-stack rewriting, same structure as i386/x86_64 suites.
- Deps/role: regexes for `%fs:0x40` checks, `__morestack(_non_split)`, stack deltas, failures, and mixed-mode rejection. Risk/study: depends on x32 disassembler syntax and register-width conventions.

## `sources/binutils-gdb/gold/testsuite/split_x32_1.s`
- Purpose: baseline x32 split-stack mutual-call fixture.
- Symbols/config: `fn1`, `fn2`, `%fs:0x40`, split-stack note. Role: validates ordinary split-stack call preservation/patching. Risk/study: uses `%r10d` for stack-probe temp, which is part of expected pattern.

## `sources/binutils-gdb/gold/testsuite/split_x32_2.s`
- Purpose: x32 split-stack callers into non-split `fn3`.
- Symbols/config: calls `fn3`, split-stack note. Role: linker should synthesize non-split transition logic. Risk/study: paired with `split_x32_n.s`.

## `sources/binutils-gdb/gold/testsuite/split_x32_3.s`
- Purpose: x32 adjustment-failure case.
- Symbols/config: frame-pointer prologue with split-stack note. Role: negative matcher test. Risk/study: expects diagnostic, not successful rewriting.

## `sources/binutils-gdb/gold/testsuite/split_x32_4.s`
- Purpose: x32 permitted-adjustment case via `.note.GNU-no-split-stack`.
- Symbols/config: same as `3.s` plus no-split note. Role: ensures failure can be tolerated under opt-out metadata. Risk/study: metadata-driven behavior check.

## `sources/binutils-gdb/gold/testsuite/split_x32_n.s`
- Purpose: non-split callee `fn3` for x32 suite.
- Symbols/config: single `retq`, no split note. Role: external target distinguishing split/non-split transition logic. Risk/study: minimal.

## `sources/binutils-gdb/gold/testsuite/split_x86_64.sh`
- Purpose: validates x86-64 split-stack rewriting and diagnostics.
- Deps/role: regexes for `%fs:0x70`, inserted calls, stack deltas, failures, and mixed-mode errors. Risk/study: mirrors i386/x32; useful for cross-arch comparison.

## `sources/binutils-gdb/gold/testsuite/split_x86_64_1.s`
- Purpose: baseline x86-64 split-stack mutual-call case.
- Symbols/config: `fn1`, `fn2`, split-stack note, `%r10` temp. Role: exercises standard call-site transformations. Risk/study: instruction sequence shape is deliberate for matcher compatibility.

## `sources/binutils-gdb/gold/testsuite/split_x86_64_2.s`
- Purpose: x86-64 split-stack callers to non-split `fn3`.
- Symbols/config: calls `fn3`, split-stack note. Role: expects `__morestack_non_split` path. Risk/study: paired with `_n.s`.

## `sources/binutils-gdb/gold/testsuite/split_x86_64_3.s`
- Purpose: x86-64 adjustment-failure negative case.
- Symbols/config: frame-pointer prologue with split-stack note. Role: matcher should fail. Risk/study: protects against unsafe transformations.

## `sources/binutils-gdb/gold/testsuite/split_x86_64_4.s`
- Purpose: permitted-adjustment case using no-split note.
- Symbols/config: same body as `3.s` plus `.note.GNU-no-split-stack`. Role: checks metadata escape hatch. Risk/study: behavior depends on linker honoring both notes.

## `sources/binutils-gdb/gold/testsuite/split_x86_64_n.s`
- Purpose: non-split callee `fn3` for x86-64 tests.
- Symbols/config: simple return, no split note. Role: target for non-split transition generation. Risk/study: trivial provider.

## `sources/binutils-gdb/gold/testsuite/start_lib_test_1.c`
- Purpose: first member for `--start-lib/--end-lib` test; `t1()` calls `t2()`.
- Symbols/deps: external `t2`. Integration: ensures archive-like on-command-line grouping resolves internal references. Risk/study: no runtime oracle here; linkage is the point.

## `sources/binutils-gdb/gold/testsuite/start_lib_test_2.c`
- Purpose: second library member providing `t2()`.
- Symbols/config: empty `t2`. Integration: should be pulled because `t1` references it within the start-lib block. Risk/study: intentionally no side effects.

## `sources/binutils-gdb/gold/testsuite/start_lib_test_3.c`
- Purpose: dead-member candidate for `--start-lib/--end-lib` test.
- Symbols/config: `static char t3[]` marked `used`. Role: presence lets test ensure unused members are not dragged in unnecessarily. Risk/study: `used` preserves emission into object, but linker may still discard the member.

## `sources/binutils-gdb/gold/testsuite/start_lib_test_main.c`
- Purpose: executable entry point for start-lib test; calls `t1()`.
- Symbols/deps: external `t1`, unused argc/argv annotations. Integration: single unresolved reference that should trigger library-member extraction chain. Risk/study: success is just returning `0`.

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def.sh`
- Purpose: checks that a non-weak reference to `weak_def` stays `GLOBAL UND`, not weakened because the DSO definition is weak.
- Deps/role: grep over symbol table dump. Risk/study: guards symbol-binding semantics across shared-library resolution.

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_1.c`
- Purpose: executable/source side of strong-reference-to-weak-DSO-definition test.
- Symbols/deps: strong extern `weak_def()`, `main()` calls it. Integration: produces undefined reference whose binding should remain strong. Risk/study: runtime is irrelevant; link symbol metadata is the test target.

## `sources/binutils-gdb/gold/testsuite/strong_ref_weak_def_2.c`
- Purpose: shared-library side defining `weak_def` as a weak function.
- Symbols/config: `__attribute__((weak)) weak_def`. Integration: provider DSO for the binding test. Risk/study: simple definition; interesting part is ELF symbol binding.

## `sources/binutils-gdb/gold/testsuite/test.cc`
- Purpose: tiny unit-test framework for gold’s internal C++ tests.
- Symbols/config: `Test_framework::run/fail/error`, `Register_test` linked-list registration, `current_report` static. Integration: common harness for unit-style tests, separate from shell-based tests. Risk/study: registration order is reverse construction order because of head insertion.

## `sources/binutils-gdb/gold/testsuite/test.h`
- Purpose: declarations/macros for the simplistic C++ test framework.
- Symbols/config: `Test_framework`, `Test_report`, `Register_test`, macros `CHECK` and `ERROR`. Integration: lightweight assert/report layer usable from gold unit tests. Risk/study: `CHECK` assumes `Test_framework::report()` is valid during test execution only.

## `sources/binutils-gdb/gold/testsuite/testfile.cc`
- Purpose: defines dummy ELF targets/selectors plus hand-crafted in-memory ELF object byte arrays for parser/unit tests.
- Symbols/config: template `Target_test<size,big_endian>`, `Target_selector_test`, target-info structs, `test_file_1_*` byte arrays for 32/64-bit, LE/BE. Integration: lets tests exercise gold without real toolchain-produced objects. Risk/study: high maintenance; byte offsets, section headers, and sizes must stay internally consistent across ELF variants.

## `sources/binutils-gdb/gold/testsuite/testfile.h`
- Purpose: extern declarations for dummy targets and handcrafted ELF byte arrays from `testfile.cc`.
- Symbols/deps: `gold::Target*` pointers and `test_file_1_*` buffers/sizes. Integration: shared interface for tests consuming synthetic objects. Risk/study: names encode class/endianness explicitly; callers must match correctly.

## `sources/binutils-gdb/gold/testsuite/testmain.cc`
- Purpose: entry point for the internal C++ test framework.
- Symbols/config: sets `gold::program_name`, constructs `Test_framework`, runs all registered tests, exits with failure count. Integration: batch runner for `Register_test` users. Risk/study: exit code equals number of failures, not just boolean success.

## `sources/binutils-gdb/gold/testsuite/text_section_grouping.cc`
- Purpose: emits `.text.hot.*`, `.text.startup.*`, and `.text.unlikely.*` functions to test section grouping/reordering.
- Symbols/config: `hot_*`, `startup_*`, `unlikely_*`, trivial `main`. Integration: linker should group by prefix unless `--no-text-reorder` is used. Risk/study: symbol order in dumps is the observable outcome.

## `sources/binutils-gdb/gold/testsuite/text_section_grouping.sh`
- Purpose: validates grouped and non-grouped function ordering for text-section reordering.
- Deps/role: `awk` relative-order checks on two outputs: default grouping and `--no-text-reorder`. Risk/study: comments document intended precedence: unlikely < startup < hot.

## `sources/binutils-gdb/gold/testsuite/text_unlikely_segment.cc`
- Purpose: emits a function in `.text.unlikely` to test `-z text-unlikely-segment`.
- Symbols/config: `foo()` in `.text.unlikely`, trivial `main`. Integration: source-side trigger for special segment placement. Risk/study: only one unlikely section keeps the mapping expectation simple.

## `sources/binutils-gdb/gold/testsuite/text_unlikely_segment.sh`
- Purpose: checks `.text.unlikely` is alone in its own segment in readelf’s section-to-segment mapping.
- Deps/role: `awk` scans for the section and a line where it is the sole listed section. Risk/study: formatting-sensitive but directly tests the feature contract.

## `sources/binutils-gdb/gold/testsuite/thin_archive_main.cc`
- Purpose: executable harness for thin-archive resolution tests.
- Symbols/deps: external `t1`, `<cassert>`, expects `t1()==0x4321`. Integration: confirms chain resolution across thin/nested archives. Risk/study: magic result encodes call chain `4 -> 3 -> 2 -> 1`.

## `sources/binutils-gdb/gold/testsuite/thin_archive_test_1.cc`
- Purpose: first node in chained-call thin-archive test.
- Symbols/deps: external `t2`, returns `(t2() << 4) | 1`. Integration: should be extractable from multiple archive arrangements. Risk/study: nibble-packing makes chain correctness easy to verify.

## `sources/binutils-gdb/gold/testsuite/thin_archive_test_2.cc`
- Purpose: second node in thin-archive call chain.
- Symbols/deps: external `t3`, returns `(t3() << 4) | 2`. Integration: tests cross-archive member discovery. Risk/study: same bit-encoding pattern.

## `sources/binutils-gdb/gold/testsuite/thin_archive_test_3.cc`
- Purpose: third node in thin-archive call chain.
- Symbols/deps: external `t4`, returns `(t4() << 4) | 3`. Integration: ensures later archive members and nested archives resolve correctly. Risk/study: simple by design.

## `sources/binutils-gdb/gold/testsuite/thin_archive_test_4.cc`
- Purpose: terminal node in thin-archive chain.
- Symbols/config: `t4()` returns `4`. Integration: base value for accumulated `0x4321` result. Risk/study: none.

## `sources/binutils-gdb/gold/testsuite/thumb_bl_in_range.s`
- Purpose: ARM/Thumb fixture placing backward and forward `bl` targets just within branch range.
- Symbols/config: `_backward_target`, `_forward_target`, `_backward_test`, `_forward_test`, `_start`, padding via `.space`. Integration: lets linker prove no stubs are needed. Risk/study: exact padding/alignment is critical; comment typo in `.type` label name is benign if assembler ignores symbol-name string mismatch.

## `sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range.s`
- Purpose: Thumb `bl` targets just outside range so linker must emit stubs.
- Symbols/config: strategic `.align 8`, `.space`, mode switches between Thumb and ARM. Integration: used by disassembly-based stub-placement tests. Risk/study: stub table alignment is deliberate so addresses are predictable.

## `sources/binutils-gdb/gold/testsuite/thumb_bl_out_of_range_local.s`
- Purpose: same out-of-range Thumb `bl` case, but with local labels as branch targets.
- Symbols/config: local `.Lbackward_target` / `.Lforward_target`, alignment/mode-switch scaffolding. Integration: ensures stub logic also handles local symbols. Risk/study: local-symbol handling can differ in linker relaxation code paths.

## `sources/binutils-gdb/gold/testsuite/thumb_blx_in_range.s`
- Purpose: Thumb/Thumb-2 `blx` in-range fixture, accounting for Thumb PC/bit-1 branch semantics.
- Symbols/config: ARM-mode targets, Thumb-mode callers, padding and `nop.n` to control branch base alignment. Integration: should not need veneers/stubs. Risk/study: comments explain non-obvious range math; alignment is essential.

## `sources/binutils-gdb/gold/testsuite/thumb_blx_out_of_range.s`
- Purpose: Thumb `blx` out-of-range fixture forcing stub generation.
- Symbols/config: padding, forced alignment, ARM/Thumb mode switches, forward-call placement at address `n*4+2`. Integration: tests linker’s handling of BLX range and low-bit semantics. Risk/study: comment says `blx` but source uses `bl` mnemonics in places; the target/mode context is the real test.

## `sources/binutils-gdb/gold/testsuite/tls_pie_test.sh`
- Purpose: ensures PIE executables with TLS symbols do not retain dynamic relocations for known-at-link-time TLS offsets.
- Deps/role: rejects `o1 + 0`, `o2 + 0`, `o3 + 0` in relocation dump. Risk/study: negative test; exact dump syntax matters.

## `sources/binutils-gdb/gold/testsuite/tls_test.cc`
- Purpose: core TLS runtime test library covering uninitialized/initialized TLS, static/global TLS, address-taking, cross-file TLS, OpenMP TLS-common hook, and 128-bit TLS object behavior.
- Symbols/config: many `__thread` vars (`v1..v6`, `p1/p2`, `v12`, extern `o1/o2/o3`), helpers `f5a/b`, `f6a/b`, `f10a/b`, tests `t1..t12`, `t_last`, macro `CHECK_EQ_OR_RETURN`. Integration: linked with `tls_test_main.cc` and `tls_test_file2.cc`, optionally as shared library. Risk/study: thread-local state progression is order-sensitive; comments describe the intended thread choreography.

## `sources/binutils-gdb/gold/testsuite/tls_test.h`
- Purpose: declarations for TLS test functions and cross-file TLS variables.
- Symbols/config: prototypes for `t1..t_last`, address-taking helpers, `extern "C"` hooks `t11/t11_last`, extern TLS vars `o1/o2/o3`. Integration: shared API across test files and main harness. Risk/study: mixes C and C++ linkage intentionally.

## `sources/binutils-gdb/gold/testsuite/tls_test_c.c`
- Purpose: tests TLS common symbols using OpenMP `threadprivate`, since GCC exposes that form from C/OpenMP.
- Symbols/config: `v7` under `#ifdef HAVE_OMP_SUPPORT`, functions `t11`, `t11_last`, macro `CHECK_EQ_OR_RETURN`. Integration: optional part of broader TLS suite. Risk/study: behavior is conditional; without OpenMP support these functions degenerate to always-success.

## `sources/binutils-gdb/gold/testsuite/tls_test_file2.cc`
- Purpose: defines external TLS variables used to test cross-file TLS access.
- Symbols/config: `__thread int o1; o2 = -2; o3;`. Integration: paired with `tls_test.cc` to ensure linker handles inter-object TLS correctly. Risk/study: initialized vs uninitialized mix is intentional.

## `sources/binutils-gdb/gold/testsuite/tls_test_main.cc`
- Purpose: multithreaded runtime harness for TLS tests.
- Symbols/config: POSIX threads, semaphores, `Sem_set`, `thread_routine`, `check`, `failed`; macros `safe_lock/unlock`. Integration: runs tests in main thread and two coordinated worker threads to confirm per-thread TLS isolation and persistence. Risk/study: semaphore choreography is central; any ordering bug could mimic TLS failure.

## `sources/binutils-gdb/gold/testsuite/two_file_shared.sh`
- Purpose: checks debug-info address operations in a shared-library/two-file scenario are not left as zero.
- Deps/role: greps DWARF dump for `DW_OP_addr: 0`. Risk/study: negative oracle over debug info, not runtime behavior.

## `sources/binutils-gdb/gold/testsuite/two_file_test.h`
- Purpose: shared interface for a large two-file linkage test suite.
- Symbols/config: prototypes `t1..t18`, globals `v2/v3/v4/v5`, function-pointer-returning helpers, string/wide-string constants/macros. Integration: used across multiple executable/shared-library/incremental-link variants. Risk/study: header documents each tested linkage pattern indirectly via symbol inventory.

## `sources/binutils-gdb/gold/testsuite/two_file_test_1.cc`
- Purpose: first half of the main two-file integration test, covering code/data/common references, offset references, function pointers, address equality, constant merging, and string-array/code-returned strings.
- Symbols/config: tests `t1..t18` except providers, globals `p6..p9`, `pfn`, `f11a`. Integration: consumer side of nearly every cross-file relocation pattern. Risk/study: broad coverage makes this a key regression source; note `t14/t15` exist but are not called by `two_file_test_main.cc` in the visible prompt.

## `sources/binutils-gdb/gold/testsuite/two_file_test_1_v1.cc`
- Purpose: intentionally wrong/stubby alternate version for incremental-link tests.
- Symbols/config: several tests return incorrect expectations (`t1/t2/t3`), `t18` stubbed to `true`; other structure mirrors primary file. Integration: baseline binary is rebuilt incrementally with the real file to ensure updates propagate. Risk/study: differences are deliberate test vectors, not bugs.

## `sources/binutils-gdb/gold/testsuite/two_file_test_1b.cc`
- Purpose: supplemental file for mixed PIC/non-PIC shared-library test, specifically direct-call-after-address-taken case.
- Symbols/config: `t16a()` calls `f10()`. Integration: ensures non-PIC direct call doesn’t accidentally route through a PIC PLT entry. Risk/study: tiny but targets a subtle codegen/linkage interaction.

## `sources/binutils-gdb/gold/testsuite/two_file_test_1b_v1.cc`
- Purpose: intentionally wrong incremental-link variant of `1b.cc`.
- Symbols/config: `t16a()` expects `125` instead of `135`. Integration: used to verify incremental relink updates behavior. Risk/study: wrong result is deliberate.

## `sources/binutils-gdb/gold/testsuite/two_file_test_2.cc`
- Purpose: second half/provider file for the two-file linkage suite.
- Symbols/config: definitions for `t1_2`, `v2`, `v3`, `v4`, `v5`, `f10`, `f11b`, `f12`, `f13`, `f14`, `f15`, `t17data`, `f18`. Integration: exposes code, data, common, string constants, and function-address identity across object boundaries. Risk/study: `v3`/`v5` are runtime-initialized by main to test common-symbol behavior.

## `sources/binutils-gdb/gold/testsuite/two_file_test_2_tls.cc`
- Purpose: TLS-flavored provider variant of `two_file_test_2.cc`.
- Symbols/config: adds `__thread int tls1 = 123` and returns it from `t1_2`; otherwise mirrors main provider. Integration: exercises two-file references when one provider symbol is TLS. Risk/study: only `t1_2` behavior differs materially.

## `sources/binutils-gdb/gold/testsuite/two_file_test_2_v1.cc`
- Purpose: intentionally wrong alternate provider for incremental-link tests.
- Symbols/config: changed return/data values (`t1_2`, `v2`, `v4`, `f10`, `t17data`, `f18`) while structure stays the same. Integration: used to confirm incremental relink repairs stale content. Risk/study: all discrepancies are deliberate.

## `sources/binutils-gdb/gold/testsuite/two_file_test_main.cc`
- Purpose: main harness for the standard two-file tests.
- Symbols/config: initializes common-like `v3` and copies `v4` into `v5`, then `assert`s a long list of test functions. Integration: single runtime oracle spanning multiple linkage patterns. Risk/study: visible harness omits `t14` and `t15`, so string constant tests may be exercised elsewhere or not at runtime in this subset.

## `sources/binutils-gdb/gold/testsuite/two_file_test_tls.cc`
- Purpose: TLS-aware main harness variant for two-file tests.
- Symbols/config: extern `__thread int tls1`, same common-data initialization and asserts as normal harness plus `assert(tls1 == 123)`. Integration: verifies normal cross-file tests still pass when one provider symbol is TLS. Risk/study: same omission of `t14/t15` applies.

## `sources/binutils-gdb/gold/testsuite/undef_symbol.cc`
- Purpose: deliberately creates an undefined reference to global `a` via static object construction.
- Symbols/config: `extern int a`, class `Foo`, static `foo`. Integration: linked into a shared object to ensure gold reports undefined-reference errors with debug info present. Risk/study: undefined reference is in constructor initialization, not in `main`.

## `sources/binutils-gdb/gold/testsuite/undef_symbol.sh`
- Purpose: checks the linker emitted the expected undefined-reference error for `a`.
- Deps/role: greps `undef_symbol.err` for exact message text. Risk/study: depends on stable error wording including output file name.

## `sources/binutils-gdb/gold/testsuite/undef_symbol_main.cc`
- Purpose: trivial `main()` for undefined-symbol test scenarios.
- Symbols/config: returns `0`. Integration: likely links against the problematic shared object or variant under test. Risk/study: runtime irrelevant; included to complete an executable.

## `sources/binutils-gdb/gold/testsuite/ver_matching_def.cc`
- Purpose: dense symbol-definition fixture for version-script pattern matching.
- Symbols/config: global/local C and C++ symbols across namespaces, overloads, variables, and explicit `.symver` override for `blaza2@@V2`. Integration: linked with `version_script.map` then inspected by `ver_matching_test.sh`. Risk/study: symbol names are chosen to stress globbing, quoted C++ signatures, namespace patterns, and script-local exclusions.

## `sources/binutils-gdb/gold/testsuite/ver_matching_test.sh`
- Purpose: validates version-script matching results for `ver_matching_def.cc`.
- Deps/role: checks expected version tags (`V1`, `V2`), absence of `Base` bindings for globals, correct exclusion of locals like `foo1` and linker-added `__bss_start`. Risk/study: very comprehensive oracle for pattern semantics.

## `sources/binutils-gdb/gold/testsuite/ver_test.h`
- Purpose: shared declarations/macros for versioned-symbol runtime tests.
- Symbols/config: optional `TRACE`, `t1..t4`, C-linkage functions `t1_2..t4_2a`. Integration: used across main executable and versioned DSOs. Risk/study: trace macro helps diagnose interposition paths.

## `sources/binutils-gdb/gold/testsuite/ver_test_1.cc`
- Purpose: runtime check that an unversioned function in one file overrides a versioned shared-library function.
- Symbols/config: `t1()` calls `t1_2()` and expects `11`. Integration: consumer-side assertion in version-interposition suite. Risk/study: actual provider split across other files/scripts.

## `sources/binutils-gdb/gold/testsuite/ver_test_1.sh`
- Purpose: ensures protected/hidden symbols are not emitted as `GLOBAL HIDDEN`.
- Deps/role: greps symbol dump for forbidden combination. Risk/study: visibility correctness rather than version tags.

## `sources/binutils-gdb/gold/testsuite/ver_test_10.sh`
- Purpose: checks global/local symbol selection under version scripts.
- Deps/role: expects `t3_2` global and `t4_2` local in `ver_test_10.syms`. Risk/study: concise oracle for local-exposure filtering.

## `sources/binutils-gdb/gold/testsuite/ver_test_13.c`
- Purpose: defines `foo` with explicit non-default version `foo@VER_0` via `.symver`.
- Symbols/config: asm alias, plain `foo()` definition. Integration: paired with script test ensuring version script does not upgrade it to default. Risk/study: tiny but targets subtle precedence between source `.symver` and version script.

## `sources/binutils-gdb/gold/testsuite/ver_test_13.sh`
- Purpose: verifies `foo@VER_0` exists and `foo@@VER_0` does not.
- Deps/role: grep-based symbol-table oracle for PR gold/18703. Risk/study: directly tests default-vs-non-default version handling.

## `sources/binutils-gdb/gold/testsuite/ver_test_14.sh`
- Purpose: validates version-script effects on selected C++ symbols and that `t4_2a` stays unversioned/base-hidden as intended.
- Deps/role: regexes allow optional address fields in symbol dump. Risk/study: checks both positive versioning and absence of unintended `Base` entries.

## `sources/binutils-gdb/gold/testsuite/ver_test_2.cc`
- Purpose: provider/helper file in versioning tests; `t3_2()` calls `t1_2()`, `t4_2()` calls `t4_2a()`.
- Symbols/config: `TRACE`-guarded functions. Integration: exercises explicit version lookup and main-program override through another shared object layer. Risk/study: indirection is the interesting part.

## `sources/binutils-gdb/gold/testsuite/ver_test_2.sh`
- Purpose: checks `t1_2` is exported with version `VER2`.
- Deps/role: simple grep over symbol dump. Risk/study: complements runtime tests with direct ELF metadata validation.

## `sources/binutils-gdb/gold/testsuite/ver_test_3.cc`
- Purpose: defines hidden `t1_2()` returning `11`.
- Symbols/config: `__attribute__((visibility("hidden")))`. Integration: local override used in version-interposition scenario. Risk/study: hidden visibility should prevent normal external resolution.

## `sources/binutils-gdb/gold/testsuite/ver_test_4.cc`
- Purpose: main source of explicitly versioned definitions using `.symver`.
- Symbols/config: `t1_2@`, `t1_2@@VER2`, `t2_2@VER1`, `t2_2@@VER2`, unversioned `t4_2a` later script-versioned. Integration: foundational DSO for many version tests. Risk/study: symbol-version assembly directives are the key mechanism.

## `sources/binutils-gdb/gold/testsuite/ver_test_4.sh`
- Purpose: checks versioned symbols and version-definition ABS symbols are visible in output.
- Deps/role: inspects only output before `.symtab` marker. Risk/study: validates both symbol aliases and creation of version nodes `VER1`/`VER2`.

## `sources/binutils-gdb/gold/testsuite/ver_test_5.cc`
- Purpose: helper file where `t3_2()` calls `t2_2()`, used to check default-version reference binding.
- Symbols/config: one function. Integration: consumer of a multiply-versioned symbol inside another linked unit. Risk/study: simple code, subtle symbol-version resolution.

## `sources/binutils-gdb/gold/testsuite/ver_test_5.sh`
- Purpose: checks `t3_2@@VER5` and dependency on `t2_2@VER2`.
- Deps/role: symbol-table oracle for script-controlled default versioning. Risk/study: validates both produced and referenced versions.

## `sources/binutils-gdb/gold/testsuite/ver_test_6.c`
- Purpose: tests that a common symbol in the main program overrides a versioned DSO symbol.
- Symbols/config: global `int t3_2;`, `main()` returns it. Integration: classic common-vs-shared-definition precedence case. Risk/study: no runtime setup; zero return indicates main-program common won.

## `sources/binutils-gdb/gold/testsuite/ver_test_7.cc`
- Purpose: tests weak duplicate symbol handling with versions after a hidden `.symver` definition.
- Symbols/config: weak `extern "C" int t2_2()` returning `23`. Integration: guards against bug where later weak symbol accidentally re-exposed earlier hidden version. Risk/study: ELF version/visibility interaction is subtle.

## `sources/binutils-gdb/gold/testsuite/ver_test_7.sh`
- Purpose: checks both `t2_2@@VER2` and `t2_2@VER1` exist.
- Deps/role: direct symbol-table validation for weak duplicate/version behavior. Risk/study: confirms both default and non-default versions survive.

## `sources/binutils-gdb/gold/testsuite/ver_test_8.sh`
- Purpose: ensures `_GLOBAL_OFFSET_TABLE_` / `.TOC.` is defined only once in a versioned shared object.
- Deps/role: counts matching lines in symbol dump. Risk/study: platform-dependent naming handled by regex.

## `sources/binutils-gdb/gold/testsuite/ver_test_9.cc`
- Purpose: plain executable-side definitions used in some version tests.
- Symbols/config: `t1()` true, `t2_2()` returns `22`, `t3_2()` returns `12`, `t4_2()` returns `42`. Integration: provides unversioned/main-program overrides. Risk/study: complements DSO variants to test precedence.

## `sources/binutils-gdb/gold/testsuite/ver_test_main.cc`
- Purpose: main runtime harness for versioned symbol/interposition tests.
- Symbols/config: asserts `t1..t4`, defines unversioned `t4_2a()` returning `42`, and local wrappers `t2/t3/t4`. Integration: verifies default-version selection, explicit-version calls, and main-program override of DSO-defined default versions. Risk/study: comments are the clearest study guide to intended dynamic-link semantics.

## `sources/binutils-gdb/gold/testsuite/ver_test_main_2.cc`
- Purpose: tiny program asserting `t1_2() == 12`.
- Symbols/config: `main()` only. Integration: likely tests direct call to default-versioned symbol from a consumer. Risk/study: single-purpose runtime oracle.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr16504.sh`
- Purpose: checks LTO preserves correct versions for undefined/function and IFUNC symbols.
- Deps/role: expects undefined `foo@VER2` and defined resolver-facing `foo@@VER1`. Risk/study: regex allows IFUNC type spelling variation.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr16504_a.c`
- Purpose: simple base implementation `foo()` returning `"x"`.
- Symbols/config: one function. Integration: part of IFUNC/version LTO regression setup. Risk/study: provider body unimportant; symbol identity matters.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr16504_b.c`
- Purpose: defines versioned alias `foo@VER2` and an IFUNC `foo` resolved by `resolve_foo`.
- Symbols/config: `.symver new_foo,foo@VER2`, `__attribute__((ifunc("resolve_foo")))`. Integration: reproduces PR16504 around versioned undefs with IFUNC/LTO. Risk/study: tricky because one logical name participates in both versioned aliasing and IFUNC resolution.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr23409.sh`
- Purpose: verifies linker-generated symbols `_end`, `_edata`, `__bss_start` get correct default version `@@VER1`.
- Deps/role: positive and negative grep checks. Risk/study: guards linker-synthesized symbol versioning, not user-defined symbols.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830.sh`
- Purpose: ensures symbols explicitly marked `foo@GLIBC_2.2.5` stay non-default in both test outputs.
- Deps/role: checks presence of single-`@` and absence of double-`@@`. Risk/study: regression around accidental default-version promotion.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830_a.c`
- Purpose: plain unversioned `foo()` definition.
- Symbols/config: one function. Integration: one half of PR31830 comparison matrix. Risk/study: used to contrast against explicit symver variant.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830_b.c`
- Purpose: defines `foo@GLIBC_2.2.5` via either GCC `__symver__` attribute or `.symver`.
- Symbols/config: compiler-version conditional, implementation function `__collector_foo_2_2`. Integration: explicit-version provider under normal compilation. Risk/study: conditional source documents toolchain feature split.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830_lto.c`
- Purpose: LTO-oriented variant mixing inline `foo`, explicit symver alias, and out-of-line `foo`.
- Symbols/config: GNU inline semantics plus same GCC-version conditional symver mechanism. Integration: stresses LTO interaction with versioned aliases. Risk/study: duplicate-looking `foo` declarations are intentional for optimizer/LTO coverage.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr31830_lto.sh`
- Purpose: same oracle as PR31830, but for LTO-generated outputs.
- Deps/role: checks non-default-only `foo@GLIBC_2.2.5`. Risk/study: confirms optimization pipeline does not rewrite symbol version kind.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr33577.sh`
- Purpose: checks unversioned symbols `foo` and `bar` remain present in both outputs for a recent regression.
- Deps/role: simple grep over two symbol dumps. Risk/study: comments mention linker-generated symbols, but the actual oracle is about user symbols.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr33577a.c`
- Purpose: defines `foo()` calling `bar()` then printing `"base"`.
- Symbols/config: extern `bar`, stdio use. Integration: one side of unversioned-symbol regression case. Risk/study: runtime not the focus; symbol export/import status is.

## `sources/binutils-gdb/gold/testsuite/ver_test_pr33577b.c`
- Purpose: defines `bar()` and a `main()` that calls `foo()`.
- Symbols/config: stdio prints `"bar"`, external `foo`. Integration: companion executable for PR33577. Risk/study: straightforward consumer/provider split.

## `sources/binutils-gdb/gold/testsuite/version_script.map`
- Purpose: version script used by matching tests; defines version nodes `V1` and `V2` with `global`/`local` patterns, C++ signature matching, globs, and inheritance.
- Symbols/config: quoted C++ names, namespace patterns, wildcard locals like `*foo*`, local `_ [^A-Z]*`, `V2 ... } V1;`. Integration: central configuration artifact for `ver_matching_def.cc`. Risk/study: useful study file for gold’s pattern parser edge cases.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_1.cc`
- Purpose: defines weak and weak-alias symbols that should dominate competing definitions from another object/DSO.
- Symbols/config: `weak_symbol`, `strong_aliased` + weak alias `weak_aliased`, similarly suffixed `_2/_3/_4`, plus `Strong_Symbol`. Integration: input side of weak-alias resolution tests. Risk/study: aliasing is at ELF symbol level; initializer values encode which definition won.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_2.cc`
- Purpose: competing provider with strong `strong_symbol`, weaker/overridable `weak_symbol`, and alternate alias-backed values.
- Symbols/config: same alias patterns as file 1 but different values. Integration: resolution competition against file 1 and main program. Risk/study: lets tests distinguish main/DSO/object precedence per symbol.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_3.cc`
- Purpose: main-program-linked object defining `weak_symbol = 4`.
- Symbols/config: weak `weak_symbol`. Integration: intended ultimate winner for `weak_symbol` lookup. Risk/study: confirms executable-linked weak can override DSO-side weak definitions under test setup.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_4.cc`
- Purpose: shared-library observer verifying symbol resolutions as seen from a DSO.
- Symbols/config: external refs to all tested symbols, function `t1()` checks expected values. Integration: proves symbol bindings are consistent across DSO boundary, not only in main. Risk/study: comments note where alias and strong symbol need not match because overrides can split them.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_5.cc`
- Purpose: tests versioned weak aliasing.
- Symbols/config: `versioned_symbol@@VER1`, weak alias `versioned_alias@@VER2`, `t2()` validates both read as `1`. Integration: extends weak-alias tests into symbol versioning space. Risk/study: alias and target intentionally have different default versions.

## `sources/binutils-gdb/gold/testsuite/weak_alias_test_main.cc`
- Purpose: runtime harness for weak alias and versioned weak alias tests.
- Symbols/config: defines overriding `strong_aliased = 3`, `weak_aliased_2 = 6`, asserts symbol values, calls DSO observers `t1()` and `t2()`. Integration: verifies resolution from main and shared-library perspectives. Risk/study: comments clearly document expected provenance per symbol.

## `sources/binutils-gdb/gold/testsuite/weak_as_needed.sh`
- Purpose: checks weak versioned undefined reference binding with `--as-needed` libraries.
- Deps/role: expects weak undef `bar@v2`, requires `weak_as_needed_c.so` in NEEDED, forbids `weak_as_needed_b.so`. Risk/study: regression against incorrect retention of an intermediate library that first satisfied the weak ref.

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_a.c`
- Purpose: consumer defining `foo()` which weak-calls `bar()` and strong-calls `t4()`.
- Symbols/config: weak extern `bar`, strong extern `t4`. Integration: forces eventual retention of library `c` while `b` may be dropped. Risk/study: call to weak symbol is unconditional in source; runtime assumes linker/dynamic loader rules handle it.

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_b.c`
- Purpose: shared library `b` defining versioned `bar@v1`/`bar@@v2` and `baz`.
- Symbols/config: `.symver` aliases `bar_v1/bar_v2`. Integration: candidate provider that should end up not needed. Risk/study: stdout strings distinguish which DSO would have been retained.

## `sources/binutils-gdb/gold/testsuite/weak_as_needed_c.c`
- Purpose: shared library `c` defining the same versioned `bar` symbols plus required `t4`.
- Symbols/config: `.symver` aliases and `t4()`. Integration: because `t4` is needed, this DSO must be retained and should also satisfy the weak `bar`. Risk/study: test demonstrates rebinding from a dropped DSO to a retained one.

## `sources/binutils-gdb/gold/testsuite/weak_plt.sh`
- Purpose: runs `weak_plt` with `LD_PRELOAD=./weak_plt_shared.so` to test weak undefined call through PLT/runtime interposition.
- Deps/role: execution-only harness. Risk/study: environment-variable dependency is part of the test.

## `sources/binutils-gdb/gold/testsuite/weak_plt_main.cc`
- Purpose: executable with weak undefined `weak_function`; calls it only if non-null.
- Symbols/config: `extern int weak_function() __attribute__((weak))`. Integration: ensures gold emits correct callable relocation/PLT behavior for weak undefined functions. Risk/study: without preload the program should just return `0`.

## `sources/binutils-gdb/gold/testsuite/weak_plt_shared.cc`
- Purpose: preload library defining `weak_function()` returning `0`.
- Symbols/config: one function. Integration: runtime provider for `weak_plt_main.cc`. Risk/study: success is silent.

## `sources/binutils-gdb/gold/testsuite/weak_test.cc`
- Purpose: checks handling of weak symbols defined in libc by testing `environ`.
- Symbols/config: `extern char** environ`, prints failure if `NULL`. Integration: regression for copying associated GLOBAL reloc when copying a WEAK reloc. Risk/study: small source, but tied to system libc behavior.

## `sources/binutils-gdb/gold/testsuite/weak_undef.h`
- Purpose: shared declarations for weak-undefined-symbol tests.
- Symbols/config: `t1`, `t2`, `t3`. Integration: common interface across main and alternate DSOs. Risk/study: minimal.

## `sources/binutils-gdb/gold/testsuite/weak_undef_file1.cc`
- Purpose: shared library that does not define the main weak-undefined symbol but does define `link_time_only`; also weakly references `v2` from the main program.
- Symbols/config: `is_such_symbol_ = 1`, `link_time_only = 1`, weak extern `v2`, pointer `v3 = &v2`, tests `t1/t2/t3`. Integration: link-time library in runtime-substitution test. Risk/study: designed so runtime-loaded alternate library can expose whether weak undef was left unresolved incorrectly.

## `sources/binutils-gdb/gold/testsuite/weak_undef_file2.cc`
- Purpose: alternate shared library that does define the weak-undefined symbol target `no_such_symbol_` but lacks `link_time_only`.
- Symbols/config: `is_such_symbol_ = 1`, `no_such_symbol_ = 2`, weak `v2`, `v3 = &v2`, tests `t1/t2/t3`. Integration: runtime-loaded substitute in weak-undef tests. Risk/study: comparison against file1 distinguishes link-time vs runtime binding.

## `sources/binutils-gdb/gold/testsuite/weak_undef_file3.cc`
- Purpose: archive member defining `weak_undef_1` for archive-search weak-undef tests.
- Symbols/config: `int weak_undef_1 = 1;`. Integration: should not be pulled solely by a weak undefined reference. Risk/study: simple archive-search trigger.

## `sources/binutils-gdb/gold/testsuite/weak_undef_file4.cc`
- Purpose: archive member defining `weak_undef_2`.
- Symbols/config: `int weak_undef_2 = 2;`. Integration: should be pulled when `-u weak_undef_2` is on the link line despite the source reference being weak. Risk/study: contrasts with file3.

## `sources/binutils-gdb/gold/testsuite/weak_undef_lib_4.c`
- Purpose: DSO-side test that non-default weak undefined hidden/protected symbols resolve to `0` at runtime.
- Symbols/config: weak hidden `undefined`, weak protected `protected`, exported `foo()` aborts if either address is non-null. Integration: paired with `weak_undef_test_4.c`. Risk/study: directly targets recently added corner-case semantics for non-default weak undefs in DSOs.

## `sources/binutils-gdb/gold/testsuite/weak_undef_test.cc`
- Purpose: main weak-undefined-symbol regression test for executables and DSOs.
- Symbols/config: weak externs `no_such_symbol_`, `link_time_only`, pointers `p1/p2`, strong `v2 = 42`, calls `t1/t2/t3`, checks addresses/pointers for nullness. Integration: detects both improper runtime resolution of unresolved weak refs and proper resolution of weak refs from DSO back to main. Risk/study: one check is disabled for PIC/aarch64 because GOT usage changes address semantics.

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_2.cc`
- Purpose: archive-search weak-undef test main.
- Symbols/config: weak externs `weak_undef_1/2`, pointers `p1/p2`, null/non-null checks in `main()`. Integration: verifies weak refs alone do not extract archive members, but `-u` forces extraction. Risk/study: precise about address and pointer initializers, not runtime values.

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_3.c`
- Purpose: PIE test ensuring hidden/protected weak undefined symbols resolve to `0` at runtime.
- Symbols/config: weak hidden `undefined`, weak protected `protected`, `abort()` if either address is non-null. Integration: executable analogue of DSO test. Risk/study: focuses on address semantics in PIE specifically.

## `sources/binutils-gdb/gold/testsuite/weak_undef_test_4.c`
- Purpose: simple executable calling `foo()` from `weak_undef_lib_4.c`.
- Symbols/config: one extern and `main`. Integration: runtime harness for non-default weak-undef-in-DSO test. Risk/study: all logic lives in the DSO.

## `sources/binutils-gdb/gold/testsuite/weak_unresolved_symbols_test.cc`
- Purpose: source fixture for `--weak-unresolved-symbols`, where unresolved `foo` still needs GOT/dynsym handling under `-fPIE`.
- Symbols/config: unresolved `foo()`, fallback `bar()`, function pointer `p=&bar`, `main()` compares `p` to `&foo`. Integration: demonstrates why special linker option is needed to tolerate unresolved weak-like cases. Risk/study: comparison to unresolved function address is the key relocation trigger.

## `sources/binutils-gdb/gold/testsuite/x32_overflow_pc32.sh`
- Purpose: checks that an x32/x86-64 PC32 relocation overflow is diagnosed.
- Deps/role: greps `x86_64_overflow_pc32.err` for “relocation overflow” in `bar`. Risk/study: filename mismatch in comments/output target is historical; oracle focuses on error text.

## `sources/binutils-gdb/gold/testsuite/x86_64_gd_to_le.s`
- Purpose: x86-64 TLS fixture for GD/TLSDESC-to-LE relaxation.
- Symbols/config: `_start` uses `foo@TLSDESC`/`@TLSCALL`, TLS variable `foo` in `.tdata`. Integration: linker should relax descriptor loads/calls into immediate LE form when possible. Risk/study: includes unusual registers like `%r29`, likely to ensure pattern handling is generic rather than hardcoded to common regs.

## `sources/binutils-gdb/gold/testsuite/x86_64_gd_to_le.sh`
- Purpose: verifies the TLSDESC sequence was relaxed to immediate `mov` instructions.
- Deps/role: `grep -q` for `mov $0x...,%r9` and `%r29`. Risk/study: negative checks are absent; assumes these positive matches imply successful relaxation.

## `sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.s`
- Purpose: x86-64 TLS fixture for IE-to-LE relaxation across many instruction forms.
- Symbols/config: uses `foo@gottpoff(%rip)` in `add/mov` variants, with and without `{nf}`, varied destinations and addressing forms; TLS variable `foo` in `.tdata`. Integration: linker should convert GOT-based accesses to immediate offsets. Risk/study: deliberately broad opcode/register coverage, including atypical registers.

## `sources/binutils-gdb/gold/testsuite/x86_64_ie_to_le.sh`
- Purpose: validates IE-to-LE relaxation across all encoded forms in the fixture.
- Deps/role: `grep` for immediate `add/mov` replacements including `{nf}` forms and multi-register syntax. Risk/study: purely textual oracle; any disassembler syntax change would matter.

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct.sh`
- Purpose: checks GOT-indirect call/jump relaxation to direct call/jump when target is known.
- Deps/role: greps disassembly for `call <foo>` and `jmp <foo>` in separate outputs. Risk/study: only positive matches; assumes absence of GOT-indirect form follows.

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_call_to_direct1.s`
- Purpose: fixture with `call *foo@GOTPCREL(%rip)`.
- Symbols/config: `foo`, `main`. Integration: linker should relax indirect GOT call to direct call in suitable mode. Risk/study: minimal by design.

## `sources/binutils-gdb/gold/testsuite/x86_64_indirect_jump_to_direct1.s`
- Purpose: fixture with `jmp *foo@GOTPCREL(%rip)`.
- Symbols/config: `foo`, `main`. Integration: linker should relax indirect GOT jump to direct jump. Risk/study: paired with call fixture to cover both control transfers.
