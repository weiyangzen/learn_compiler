## `sources/elfutils/tests/run-debuginfod-response-headers.sh`
- Purpose/integration: end-to-end debuginfod test for PR27277 response headers and malformed-header robustness. It builds a tiny ELF, starts `debuginfod` with indexed filesystem/RPM inputs (`-F -R -d $DB -p $PORT1 -t0 -g0`), waits on metrics via helper functions from unavailable `debuginfod-subr.sh`, then drives `debuginfod-find -vvv` and inspects verbose logs for `X-DEBUGINFOD-FILE`, `X-DEBUGINFOD-SIZE`, and `X-DEBUGINFOD-ARCHIVE`.
- Risks/study notes: tightly coupled to verbose log text, metrics names, and GNU userland tools (`stat -c%s`, `grep -i`). The `socat` malformed-header path is intentionally permissive (`|| true`) and the fixed `sleep 5` is timing-sensitive.

## `sources/elfutils/tests/run-debuginfod-section.sh`
- Purpose/integration: validates debuginfod section download support for both directly indexed files (`-F`) and RPM content (`-R`). Key symbols are `RPM_BUILDID`, `BUILDID`, `DEBUGINFOD_CACHE_PATH`, and server config `-t0 -g0`; it verifies `.debug_info` and `.text` downloads against `objcopy`-extracted originals and later checks client-side section extraction from already cached executable/debuginfo files.
- Risks/study notes: depends on unavailable helpers from `debuginfod-subr.sh` plus `strip`, `readelf`, `objcopy`, `cmp`, `diff`, and `arch`. Exact content validation for RPM-backed files is gated to `x86_64`, so cross-arch coverage is weaker.

## `sources/elfutils/tests/run-debuginfod-seekable.sh`
- Purpose/integration: regression for seekable `.xz` archive extraction and fd cache behavior in debuginfod. It indexes RPM and DEB corpora with seekable archives, uses the `files` associative array to map build IDs to expected executable/debuginfo SHA-256s, and `check_all()` fetches each artifact twice to exercise both extraction and cache reuse.
- Risks/study notes: hard-codes metrics names such as `http_responses_total{result="seekable xz archive"}` and `archive fdcache`; failures may be text/metric-schema sensitive. The upgrade-path test mutates SQLite schema (`DROP TABLE buildids10_r_seekable`) only when `sqlite3` exists.

## `sources/elfutils/tests/run-debuginfod-sizetime.sh`
- Purpose/integration: verifies client-side `DEBUGINFOD_MAXSIZE` and `DEBUGINFOD_MAXTIME` limits against a local server. It builds and strips a small ELF, extracts its build ID, then checks that oversized or over-time downloads are rejected and do not populate `DEBUGINFOD_CACHE_PATH`.
- Risks/study notes: validation is mostly log-based (`grep` in client/server logs) rather than explicit HTTP-code assertions. The `MAXTIME` branch is timing-sensitive and only indirectly proves timeout behavior by observing absent cache files.

## `sources/elfutils/tests/run-debuginfod-tmp-home.sh`
- Purpose/integration: exercises debuginfod client cache path precedence. After indexing a generated executable with unusual filename characters, it checks default `$HOME/.cache/debuginfod_client`, `XDG_CACHE_HOME`, legacy `$HOME/.debuginfod_client_cache`, and explicit `DEBUGINFOD_CACHE_PATH` priority ordering.
- Risks/study notes: depends on exact cache layout conventions and on unavailable `debuginfod-subr.sh` helpers. The legacy-cache copy uses `|| true`, so stale negative-hit artifacts or tool noise are tolerated rather than diagnosed.

## `sources/elfutils/tests/run-debuginfod-webapi-concurrency.sh`
- Purpose/integration: stresses debuginfod HTTP lookup concurrency across multiple `-C` settings (`""`, `-C`, `-C10`, `-C100`). For each server configuration it indexes tar archives, launches 64 parallel `curl` requests for the same build ID, and waits on the transfer-byte metric to confirm all `200` responses landed.
- Risks/study notes: highly timing-driven and tied to metrics naming/availability. The final `xfail` notes PR28661 too late to mask earlier failures, so this test intentionally preserves a known flaky failure signature.

## `sources/elfutils/tests/run-debuginfod-writable.sh`
- Purpose/integration: checks that `debuginfod-find` retrieves debuginfo successfully and stores cache entries read-only. It builds a test ELF, indexes it, downloads `debuginfo $BUILDID`, compares bytes against the indexed file, then asserts permissions are `-r--------`.
- Risks/study notes: permission checking is GNU `stat`-specific and string-based. This is a narrow policy test: it validates successful fetch plus final mode bits, not cache lifecycle more broadly.

## `sources/elfutils/tests/run-debuginfod-x-forwarded-for.sh`
- Purpose/integration: regression for forwarded-request hop limiting. It starts two in-memory debuginfod servers pointing at each other, with `--forwarded-ttl-limit 0` and `1`, then performs failing lookups through each to confirm one server stops forwarding while the other logs normal not-found behavior.
- Risks/study notes: coupled to exact log strings, including the misspelled `forwared-ttl-limit`. Coverage is narrow but important for loop prevention in multi-server topologies.

## `sources/elfutils/tests/run-debuglink.sh`
- Purpose/integration: simple golden-output test for the `debuglink` utility over three prerecorded inputs, two with `.gnu_debuglink` and one without. It uses `testrun_compare` from unavailable `test-subr.sh` and checks both linked filename and CRC rendering.
- Risks/study notes: only stdout format is covered; no negative CRC/path mismatch cases are exercised. This is a compact CLI contract test.

## `sources/elfutils/tests/run-declfiles.sh`
- Purpose/integration: large golden-output test for `declfiles` across DWARF 4, DWARF 5, split DWARF (`.dwo`), and packaged DWARF (`.dwp`). It validates declaration-site reporting, nesting, CU separation, and path attribution using fixed prerecorded corpora.
- Risks/study notes: extremely exacting about traversal order and printed source paths, so updates to producer output or traversal logic will churn expectations. The file is valuable as semantic coverage for declaration graph walking, especially split-DWARF/DWP handling.

## `sources/elfutils/tests/run-deleted.sh`
- Purpose/integration: tests unwinding a live process after its executable and side library have been deleted. It launches `deleted`, removes on-disk files, runs `stack -p $pid`, then checks the backtrace still reaches `main` and usually `libfunc`.
- Risks/study notes: timing-sensitive (`sleep 1`) and platform-specific, with explicit unsupported-OS exit `77` and a PPC64 exception because function naming can depend on unavailable section headers. Helper behavior comes from unavailable `backtrace-subr.sh`.

## `sources/elfutils/tests/run-disasm-bpf.sh`
- Purpose/integration: golden disassembly regression for a BPF object. The comments document how the object was synthesized by emitting every opcode byte sequence and patching `e_machine` to `0xf7`, then `objdump -d` output is compared with a recorded expectation file.
- Risks/study notes: only the prepared corpus is tested; the generator is documentation, not runtime logic. This is primarily a decoder/output stability test for the BPF backend.

## `sources/elfutils/tests/run-disasm-riscv64.sh`
- Purpose/integration: golden disassembly test for RISC-V64, comparing `objdump -d` against a prerecorded expectation. The unreachable block after `exit $?` documents how the object was generated from a dense list of 32-bit and compressed instruction encodings.
- Risks/study notes: test coverage is broad because the corpus contains many opcode forms, but maintenance relies on static binaries plus a static expectation file. The generator is informative only; runtime does not rebuild the corpus.

## `sources/elfutils/tests/run-disasm-x86-64.sh`
- Purpose/integration: host-gated x86-64 disassembly regression. On `uname -m == x86_64`, it compiles `testfile45.S` with `${CC} -m64` and checks `objdump -d` output against `testfile45.expect`.
- Risks/study notes: coverage depends on host architecture and toolchain support. It tests integrated assembly + disassembly behavior, not just decoding of a fixed binary.

## `sources/elfutils/tests/run-disasm-x86.sh`
- Purpose/integration: x86 32-bit disassembly regression, enabled on `x86_64` and `i?86`. It compiles `testfile44.S` with `${CC} -m32` and compares objdump output to a golden file.
- Risks/study notes: sensitive to 32-bit multilib availability and skipped on non-x86 hosts. Like the x86-64 variant, it validates assembler/decoder agreement for a live-built object.

## `sources/elfutils/tests/run-dwarf-die-addr-die.sh`
- Purpose/integration: broad smoke suite for `dwarf-die-addr-die` over debug-types, DWZ multi-file debug, PPC64 debug, DWARF 4/5, split DWARF `.dwo`, and a self-test. It is aimed at ensuring DIE lookup by address works across multiple packaging/layout styles.
- Risks/study notes: exit-code only; it does not pin output. That makes it good crash/regression coverage but weaker at catching subtle semantic drift.

## `sources/elfutils/tests/run-dwarf-getmacros.sh`
- Purpose/integration: exact-output validation for macro decoding across legacy macro sections, nested include stacks, invalid opcode handling, and DWP/split-DWARF CUs. Important inputs are fixed offsets like `0xb` and `0x84`, plus very large golden macro expansions that encode expected parser behavior.
- Risks/study notes: expectations are compiler-version and producer-format sensitive, so this file is intentionally brittle but high value. The comment excludes one ambiguous `testfile-dwp-4` case because of a referenced GCC bug.

## `sources/elfutils/tests/run-dwarf-getstring.sh`
- Purpose/integration: golden-output regression for `dwarf-getstring` over `testfile11`, expecting a long ordered list of DWARF string table contents. It checks that string traversal returns all entries and preserves order/rendering.
- Risks/study notes: narrow corpus, exact output. Good for API/output stability, weak for broader feature coverage.

## `sources/elfutils/tests/run-dwarf-ranges.sh`
- Purpose/integration: validates range-list decoding for a no-`low_pc` object and for linked DWARF 4/5 debug files. It queries specific DIE offsets and expects exact printed ranges, including base-address semantics.
- Risks/study notes: tightly coupled to prerecorded binaries and absolute addresses. Useful as a regression suite for historical DWARF range handling bugs, not as generalized fuzz coverage.

## `sources/elfutils/tests/run-dwarfcfi.sh`
- Purpose/integration: golden-output test for `dwarf_getcfi` on debug-frame-only corpora across x86, x86_64, PPC32/64, ARM, and AArch64. It checks the selected FDE range, return-address register, CFA expression, and first ten register rules.
- Risks/study notes: only one probe PC per file is examined. Still, the output is semantically rich and exercises architecture-specific unwind rule decoding.

## `sources/elfutils/tests/run-dwelf_elf_e_machine_string.sh`
- Purpose/integration: ensures every `EM_*` constant in `libelf/elf.h` is recognized by `dwelf_elf_e_machine_string`. The script derives names via `grep`, preprocesses them with `gcc -E` to numbers, and passes all numeric values to a test binary.
- Risks/study notes: clever because it tracks header growth automatically, but it depends on `elf.h` formatting and shell text processing (`grep`, `cut`, `xargs`, `tail`). It covers completeness of mapping rather than per-value string content in the shell itself.

## `sources/elfutils/tests/run-dwelfgnucompressed.sh`
- Purpose/integration: validates detection of GNU-style compressed sections in 32/64-bit little- and big-endian test files. It compares section index and stored compressed size as reported by the `dwelfgnucompressed` helper binary.
- Risks/study notes: only GNU compression is covered here; ELF gABI compression is tested elsewhere. Expectations are exact and section-index sensitive.

## `sources/elfutils/tests/run-dwfl-addr-sect.sh`
- Purpose/integration: regression for mapping addresses back to section numbers and offsets in offline ELF files. It probes a few hardcoded addresses against `testfile43` and `testfile50` and checks the `dwfl-addr-sect` CLI output.
- Risks/study notes: tiny surface area, but it captures one libdwfl API contract precisely. Exact formatting and section numbering are part of the asserted behavior.

## `sources/elfutils/tests/run-dwfl-bug-offline-rel.sh`
- Purpose/integration: targeted regression for a historical offline related-debug-file issue. It runs `dwflmodtest -e testfile36` and expects to see the module first as raw ELF, then with separate DWARF from `testfile36.debug`.
- Risks/study notes: very narrow historical test. Strongly tied to output wording from the helper binary.

## `sources/elfutils/tests/run-dwfl-core-noncontig.sh`
- Purpose/integration: tests libdwfl handling of core files with non-contiguous segments and nested module address spaces. It first runs a dedicated helper, then normalizes `unstrip -n --core` output through `sed`, `cut`, and `sort` to compare only base/build-id tuples that should remain stable across installations.
- Risks/study notes: one of the more environment-aware tests; it deliberately strips volatile path details. Still depends on a prerecorded core captured from a specific systemd-coredump/kernel/userspace setup.

## `sources/elfutils/tests/run-dwfl-report-elf-align.sh`
- Purpose/integration: validates `dwfl-report-elf-align` against a shared object with unusual `PT_LOAD` alignment and a captured runtime mapping. Inputs are a module base, an in-function PC, and symbol `shlib`, so the test is really about address relocation math.
- Risks/study notes: single-case but high-value because alignment bugs are subtle. The long comment is effectively the ABI/memory-model rationale for the chosen numbers.

## `sources/elfutils/tests/run-dwfl-report-offline-memory.sh`
- Purpose/integration: exercises reporting ELF/archive contents from in-memory buffers. It runs a helper on a shared object, a normal archive, and an archive with duplicate executable members, checking only expected counts/exit success.
- Risks/study notes: shallow compared with golden-output tests; most semantics live inside the helper binary. Good smoke coverage for buffer-based libdwfl/libelf entry paths.

## `sources/elfutils/tests/run-dwfllines.sh`
- Purpose/integration: exact-output regression for `dwfllines -e`, covering CU iteration, line table enumeration, and per-row flags over two ELF files. It also runs `testrun_on_self_quiet` as a self-hosted sanity check.
- Risks/study notes: expectations are verbose and formatting-sensitive, but that makes them valuable for line-program stability. The self-run only checks non-failure, not line semantics.

## `sources/elfutils/tests/run-dwflsyms.sh`
- Purpose/integration: major golden-output harness for symbol enumeration/relocation APIs in libdwfl. It builds expected tables inline for symtab, dynsym, and minsym cases; covers separate debug files, prelinked and relocated binaries, PPC64 function descriptors (`.opd`), kernel modules, and a core file.
- Risks/study notes: maintenance-heavy and exact-text coupled, but it is one of the most important ABI-facing tests in this subset. The use of `sed` to rewrite base addresses shows it is checking relocation semantics, not just raw symbol dumps.

## `sources/elfutils/tests/run-early-offscn.sh`
- Purpose/integration: minimal smoke test for `early-offscn` on one ELF and one offset (`0x500`). It exists to keep early section lookup logic from regressing at all.
- Risks/study notes: exit-code only and very narrow. Useful as a low-cost guard, not deep functional coverage.

## `sources/elfutils/tests/run-ecp-test.sh`
- Purpose/integration: verifies that `ecp` copies `testfile10` losslessly by writing to a tempfile and running `cmp`. This is a straightforward content-preservation test.
- Risks/study notes: only one corpus is compared byte-for-byte. It checks correctness of output, not richer metadata or error paths.

## `sources/elfutils/tests/run-ecp-test2.sh`
- Purpose/integration: second `ecp` invocation on `testfile2`, mainly as a non-crash/non-error smoke test. It still writes to a tempfile but does not `cmp` the result.
- Risks/study notes: weaker than `run-ecp-test.sh` because it does not verify output identity. Coverage value is likely file-layout diversity rather than full correctness checking.

## `sources/elfutils/tests/run-elf_cntl_gelf_getshdr.sh`
- Purpose/integration: checks that section headers are identical regardless of whether an ELF is opened in READ, MMAP, or FDREAD mode. It records READ output from the helper binary and compares the other access modes against it.
- Risks/study notes: focused on API consistency rather than ELF semantics. Exact output stability of the helper is part of the contract.

## `sources/elfutils/tests/run-elfclassify-self.sh`
- Purpose/integration: self-hosted predicate checks for `elfclassify` against the built executable, its shared libraries, and possibly object files. It covers flags like `--elf-file`, `--shared`, `--loadable`, `--program`, and the negative forms.
- Risks/study notes: build-environment dependent; it explicitly skips object-file checks when build artifacts are not ELF (for example LTO bitcode). Helpers from unavailable `test-subr.sh` hide the exact self-file discovery.

## `sources/elfutils/tests/run-elfclassify.sh`
- Purpose/integration: large matrix test for classification predicates over core files, objects, archives, shared libraries, executables, kernel modules, debug-only files, compressed variants, and `--any-ar-member` queries. It uses `--print` heavily to turn predicate matches into exact file lists.
- Risks/study notes: broad CLI contract coverage, but exact file lists and comments must stay synchronized with the corpus. It also mutates files in-place with `elfcompress`, so later assertions intentionally test post-compression classification behavior.

## `sources/elfutils/tests/run-elfgetchdr.sh`
- Purpose/integration: golden-output regression for `elf_getchdr`-style metadata over GNU and ELF gABI compressed sections on 32/64-bit, little-/big-endian test files. It checks which sections are compressed and, for gABI, exact `ch_type`, `ch_size`, and `ch_addralign`.
- Risks/study notes: exact section numbering matters. This is header/metadata coverage; raw decompressed payload validation is delegated elsewhere.

## `sources/elfutils/tests/run-elfgetzdata.sh`
- Purpose/integration: validates compressed-section data access across three loader modes (`read`, `mmap`, `mem`) and both GNU/gABI compression formats. The helper prints section name plus compression type and size, so the script checks both path-independence and format recognition.
- Risks/study notes: output is large and maintenance-heavy but gives good cross-product coverage. It verifies discovery and access semantics, not the exact decompressed bytes.

## `sources/elfutils/tests/run-elflint-self.sh`
- Purpose/integration: runs `elflint --quiet --gnu-ld` on the built elfutils binaries and on compressed-self variants. This is a self-consistency smoke test for produced artifacts.
- Risks/study notes: entirely build-dependent and exit-code oriented. Good as a final guardrail, weak for pinpointing semantics beyond “self output is elflint-clean.”

## `sources/elfutils/tests/run-elflint-test.sh`
- Purpose/integration: targeted elflint regressions for copy-relocation diagnostics, quiet success on representative binaries, compressed-output revalidation, an s390x hash edge case, and `.dwo` debug-section recognition. Important knobs are `-q`, `--gnu-ld`, and `--gnu --debug`.
- Risks/study notes: selective rather than exhaustive; each corpus encodes one historical bug or class of layout. In-place compression of test files makes later checks explicitly validate compressed-section handling too.

## `sources/elfutils/tests/run-elfputzdata.sh`
- Purpose/integration: exercises the `elfputzdata` helper to decide which sections are compressible under GNU or ELF modes for representative ELF32/64/BE binaries. The output captures a policy boundary: runtime/alloc/linkage sections are rejected while debug, string, note, and some empty sections are accepted.
- Risks/study notes: exact section names, indices, and sizes are corpus-dependent. This is mostly decision-logic coverage, not a follow-up validation of rewritten files.

## `sources/elfutils/tests/run-elfstrmerge-test.sh`
- Purpose/integration: helper-driven transform test for merging ELF string tables. `testrun_elfcompress()` writes a merged output with `elfstrmerge` and immediately validates the result structurally with `elflint --gnu-ld`.
- Risks/study notes: only two corpora and no bytewise diff of merged string tables, so the emphasis is “result stays valid ELF” rather than “merge is optimal/minimal.” Good integration check for post-transform structural soundness.

## `sources/elfutils/tests/run-eu-search-cfi.sh`
- Purpose/integration: thread-safety regression for parallelized CFI searching. It gates on `check_thread_safety_enabled`, loads multiple architecture corpora, and runs the `eu_search_cfi` helper on each.
- Risks/study notes: exit-code only and inherently non-deterministic because it is looking for races. The unavailable `thread-safety-subr.sh` likely decides whether the environment can meaningfully run this.

## `sources/elfutils/tests/run-eu-search-die.sh`
- Purpose/integration: thread-safety regression for parallelized `dwarf-die-addr-die`-style searching across debug-types, DWZ, PPC64 debug, DWARF 4/5, and split DWARF corpora. It broadens concurrency coverage across several debug container styles.
- Risks/study notes: no golden output, so subtle semantic drift can pass if no race/crash occurs. Still valuable as concurrency smoke coverage over diverse inputs.

## `sources/elfutils/tests/run-eu-search-lines.sh`
- Purpose/integration: thread-safety test for parallelized line retrieval over corpora with and without line tables. It runs the `eu_search_lines` helper on `testfile`, `testfile2`, and `testfilenolines`.
- Risks/study notes: narrow success criterion is “does not fail under concurrency.” The inclusion of a no-lines input is the main edge-case signal visible in this script.

## `sources/elfutils/tests/run-eu-search-macros.sh`
- Purpose/integration: thread-safety regression for parallelized macro parsing. It reuses the same interesting corpora as `run-dwarf-getmacros.sh`, including invalid-opcode data, but only checks helper success.
- Risks/study notes: like the other `eu-search-*` tests, this is race/crash oriented rather than semantic. Fixed offsets (`0xb`, `0x84`) show it is still probing meaningful parser states.

## `sources/elfutils/tests/run-exprlocs-self.sh`
- Purpose/integration: self-hosted smoke test for `varlocs --exprlocs -e`, mainly intended to surface crashes, assertions, or leaks under valgrind. It does not validate semantic output.
- Risks/study notes: intentionally weak as a functional test, strong as a survivability test. The unavailable `testrun_on_self_quiet` hides which self artifacts are exercised.

## `sources/elfutils/tests/run-exprlocs.sh`
- Purpose/integration: detailed golden dump of DWARF expression locations for a Fortran stride/pointer case tied to GCC bug 77589. It validates `exprloc`, `data_location`, `associated`, subrange bounds, and `byte_stride` expressions in a rich DIE tree.
- Risks/study notes: exact-text and producer-format sensitive, but this is one of the strongest semantic DWARF expression tests in the subset. The long expected output is effectively executable documentation for how complex location expressions should print.

## `sources/elfutils/tests/run-find-prologues.sh`
- Purpose/integration: golden-output regression for function-prologue detection across several binaries, including plain C and C++ destructor/mangled-name cases. It checks discovered function names with start and prologue-end PCs.
- Risks/study notes: tightly coupled to exact code generation and address layouts in the prerecorded corpora. Good at catching heuristic regressions in prologue finding, but likely noisy if corpora are rebuilt differently.

## `sources/elfutils/tests/run-funcretval++11.sh`
- Purpose/integration: smoke test that `funcretval` can analyze the C++11 test binary successfully. Output is discarded, so the contract is successful execution.
- Risks/study notes: no ABI-location assertions, only non-failure. It complements stricter funcretval tests by covering a language mode/runtime combination.

## `sources/elfutils/tests/run-funcretval-struct-native.sh`
- Purpose/integration: smoke test for struct return-value analysis on the native build target using `funcretval_test_struct`. The comment explicitly says native ABI representation is not predetermined here.
- Risks/study notes: intentionally avoids golden output because native ABI varies. Useful for portability/buildbot coverage, weak for precise regression detection.

## `sources/elfutils/tests/run-funcretval-struct.sh`
- Purpose/integration: exact-output ABI regression for struct return-value locations on a RISC-V test binary. It checks symbolic return-location tuples for `main`, `dmkpt`, `mkpt`, `ldiv`, and `div`, so this is the precise semantic counterpart to the native smoke test.
- Risks/study notes: architecture-specific and tightly coupled to prerecorded DWARF plus calling convention expectations. High-value if the return-value location printer or ABI logic changes.
