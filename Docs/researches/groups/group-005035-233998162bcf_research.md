## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx.h`
Large C++ system-header fixture for analyzer tests. It declares a minimal `std` surface: iterator tags/traits, `vector`/`list`/`deque`/`forward_list`, `basic_string`, type traits, `copy`/`copy_backward`, `advance`/`next`/`prev`, smart pointers, streams, allocation APIs, `variant`, `set`/`unordered_set`, `atomic`, and global `new`/`delete`, all under `#pragma clang system_header`. Integration role is to give tests stable ABI/signature shapes and system-header semantics without pulling libc++; risk is that many definitions are intentionally partial or nonstandard, so it should be read as analyzer stimulus, not a correct STL model.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-cxx-uninitialized-object.h`
Tiny system-header fixture for uninitialized-object analysis. It defines `RecordInSystemHeader` and reference-holding `ContainerInSystemHeader<T>` so tests can check suppression/handling of fields originating from system headers. Risk is low; the only subtlety is that the template stores a reference, which matters for lifetime and initialization modeling.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-malloc.h`
System-header stub for malloc-family and related Objective-C ownership APIs. Core symbols are `malloc`, `calloc`, `free`, `alloca`; under `__OBJC__` it imports `system-header-simulator-objc.h` and declares `NSData`-style no-copy wrappers plus a `Wrapper` implementation that forwards to `freeWhenDone:1`. Integration role is to exercise analyzer ownership transfer heuristics, especially “no-copy” ObjC constructors; risk is intentional incompleteness and behavior-by-name rather than real implementation.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability-cxx.h`
Minimal C++ system-header used by nullability tests. It defines a trivial `S` with destructor and a `foo()` that creates one, mainly to ensure system-header suppression around C++ object lifetime paths. Important detail is only `#pragma clang system_header`; there is no real API surface.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-nullability.h`
Objective-C nullability fixture with `NS_ASSUME_NONNULL_BEGIN/END`, `NSObject`/`NSString`/`NSDictionary` family declarations, and a mix of explicitly nullable, nonnull, and implicitly nonnull APIs. It integrates with nullability analyzer tests by providing realistic Cocoa-style signatures, keyed subscripting, protocols, and global functions like `NSSystemFunctionTakingNonnull`. Main risk is that analyzer expectations depend on these annotations exactly; the classes are declaration-only and not semantic implementations.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-objc-dealloc.h`
System-header fixture for ObjC deallocation modeling. It declares `NSObject`, `NSRunLoop`, `NSNotificationCenter`, block release helpers, `CIFilter`, and `xpc_main`, giving tests common APIs that may release observers/blocks or interact with `dealloc`. Integration role is to trigger special-case deallocation reasoning while suppressing system-header noise.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-protobuf.h`
System-header protobuf stub for leak analysis. It defines opaque `Arena`, `MessageLite`, and especially `GetOwnedMessageInternal(Arena*, MessageLite*, Arena*)`, plus a control symbol `SomeOtherFunction(MessageLite*)`. Tests use the contrast between these two names to verify that only the recognized protobuf ownership helper causes escape/ownership transfer.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-pthread-lock.h`
System-header model for pthread and kernel-style lock APIs. It declares `pthread_mutex_t`, `lck_mtx_t`, `lck_rw_t`, init/lock/unlock/trylock/destroy functions, and fake system functions that take mutexes. Integration role is to ensure lock calls do not incorrectly invalidate argument regions; risk is all types are opaque one-field structs, so only signature-level behavior matters.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-simple-stream.h`
Simplified stdio system-header stub. It defines `FILE`, common stream functions (`fopen`, `fread`, `fgetc`, `fclose`, `exit`) and a fake wrapper type `FileStruct` consumed by `fakeSystemHeaderCall`. Tests use it to validate file-stream and system-header escape behavior without depending on real libc headers.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-valist-c23.h`
C23 varargs system-header fixture. Important configuration is `va_start` mapped to `__builtin_c23_va_start`, with `va_end`, `va_arg`, `va_copy`, plus `vprintf` and a library sink `some_library_function`. Integration role is to test analyzer support for the C23 varargs builtin surface and suppression inside system headers.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-for-valist.h`
Pre-C23 varargs system-header fixture for C/C++. It defines `restrict` for C++, `va_list` via `__builtin_va_list`, classic `va_*` macros, vararg consumers like `vprintf`/`vsprintf`/`vfprintf`/`vfscanf`, and an inline `__impl_detail` that deliberately uses `va_arg` without setup. Study note: that inline function is there specifically to prove “no warning from system header.”

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-objc.h`
Broad ObjC/CoreFoundation simulator used by many analyzer tests. It provides Cocoa object/protocol declarations, `NSLog`, `NSString`, `NSData`, `NSMutableString`, CF dictionary/string creation APIs, block-taking functions, `NSPointerArray`, constants, and no-copy initializers that often imply ownership transfer. Integration role is to emulate Apple SDK signatures closely enough for the analyzer’s name- and selector-based modeling; risk is these are ABI-shaped declarations, not faithful runtime behavior.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator.h`
Generic C system-header simulator for analyzer tests. It declares stdio/string/memory/process/signal APIs, pthread TLS, sqlite callback shapes, CoreGraphics/XPC hooks, fake system escape functions, fork/exec family, and constants/macros like `NULL`, `EOF`, `offsetof`; many tests depend on these exact signatures and `__noreturn__` attributes. Risk is mixed real and fake APIs in one header, so only analyzer-facing behavior is meaningful.

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-ill-formed.yaml`
Negative taint-config fixture. It defines a `Propagations` entry for `mySource1` with valid `DstArgs: [-1]` plus invalid extra key `NotExist`, so the parser should reject unknown fields. Study note: schema validation, not taint semantics, is the point.

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-invalid-arg.yaml`
Negative taint-config fixture for bad argument indexing. `DstArgs: [-2]` uses an invalid special index, likely testing validator bounds for destination arguments. Integration role is failure-path coverage for YAML config loading.

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config-vfs.json`
VFS overlay used to feed taint config via virtual filesystem. It maps `DIR/taint-generic-config-virtual.yaml` to external contents `DIR/taint-generic-config.yaml` using clang’s JSON VFS format. This tests config discovery through VFS rather than filesystem paths.

## `sources/llvm-project/clang/test/Analysis/Inputs/taint-generic-config.yaml`
Main generic taint configuration example. It defines `Propagations`, `Filters`, and `Sinks`, including scoped names, return-value index `-1`, variadic source/destination propagation, and sanitizers like `sanitizeCmd`. Integration role is to drive configurable taint analysis; study note: the comments document the intended contract for each schema entry and are effectively part of the test oracle.

## `sources/llvm-project/clang/test/Analysis/Inputs/virtualcall-system-header.h`
System-header virtual-call fixture. `SysBase` has pure virtual `shutdown`, `SysService` overrides it, and its destructor calls `shutdown()` with `// no-warning`. Tests use this to confirm virtual-call-in-destructor diagnostics are suppressed or treated differently in system headers.

## `sources/llvm-project/clang/test/Analysis/Issue56873.cpp`
Regression test for a former analyzer crash on array `new` with unknown size. `Issue56873_1` and `_2` allocate `new S[n]` and `new int[n]` with uninitialized `n`, then call `clang_analyzer_warnIfReached` to prove analysis continues. No ownership checking is being asserted here; reachability is the real success condition.

## `sources/llvm-project/clang/test/Analysis/LifetimeSafety/CMakeLists.txt`
Build logic for lifetime-analysis benchmarking. It requires `Python3`, builds a per-build-tree venv, installs `requirements.txt`, and adds `benchmark_lifetime_safety_analysis` that runs `benchmark.py` against `${LLVM_BINARY_DIR}/bin/clang`; Windows/non-Windows python path handling is the key configuration. Integration role is opt-in benchmark orchestration, not normal test execution.

## `sources/llvm-project/clang/test/Analysis/LifetimeSafety/benchmark.py`
Benchmark harness for lifetime-safety analysis scaling. It synthesizes C++ workloads (`cycle`, `merge`, `nested_loops`, `switch_fan_out`), compiles them with `-ftime-trace` and `-Wlifetime-safety`, extracts phase timings (`LifetimeSafetyAnalysis`, `FactGenerator`, `LoanPropagation`, `LiveOrigins`), fits a power-law complexity via `scipy`, and emits a Markdown report. Risks: external dependencies (`numpy`, `scipy`), fixed 60s timeout, and conclusions depend on trace event names remaining stable.

## `sources/llvm-project/clang/test/Analysis/MPIMock.h`
MPI mock header for analyzer tests. It defines integer stand-ins for MPI types/constants and declares common communication functions like `MPI_Isend`, `MPI_Irecv`, `MPI_Wait`, `MPI_Reduce`, plus a `std::complex` stub. Integration role is to let MPI checker tests compile and inspect request/buffer modeling without real MPI headers.

## `sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator+NewDelete.cpp`
Cross-checker test covering `unix.Malloc`, `unix.MismatchedDeallocator`, and `cplusplus.NewDelete`. It exercises double free, leak, use-after-free, freeing stack addresses, offset frees, and mismatched `malloc`/`delete` plus escape scenarios through calls/globals. Study note: several cases assert checker precedence, e.g. double-free should win over mismatched-deallocator when both are plausible.

## `sources/llvm-project/clang/test/Analysis/Malloc+MismatchedDeallocator_intersections.cpp`
Intersection test proving that enabling `unix.Malloc` plus `unix.MismatchedDeallocator` does not accidentally enable C++ `NewDelete` diagnostics. All operations are `new`/`delete` misuse cases, but the file expects no diagnostics. Its role is checker-boundary regression coverage.

## `sources/llvm-project/clang/test/Analysis/MemRegion.cpp`
MPI-checker test for descriptive names of memory regions. It passes various `MPI_Request` lvalues, array elements, and struct members to `MPI_Wait` without prior nonblocking init, expecting diagnostics to spell names like `sendReq1[1][7][9]` or `rs.req`. Integration focus is region pretty-printing, not MPI semantics broadly.

## `sources/llvm-project/clang/test/Analysis/MismatchedDeallocator-path-notes.cpp`
Path-note regression for `unix.MismatchedDeallocator`. `allocIntArray` returns `new int[c]`, `test()` passes the pointer through `changePointee`, then uses `delete`, and the file checks both the warning and the path notes in text/plist form. Important dependency is the expected plist under `Inputs/expected-plists`.

## `sources/llvm-project/clang/test/Analysis/NewDelete+MismatchedDeallocator_intersections.cpp`
Companion boundary test proving `cplusplus.NewDelete` plus `unix.MismatchedDeallocator` does not import `unix.Malloc` diagnostics. All cases misuse `malloc`/`free`, yet `expected-no-diagnostics` is required. This guards checker composability.

## `sources/llvm-project/clang/test/Analysis/NewDelete-atomics.cpp`
Regression test for intrusive-reference-count patterns using atomics. It models `RawObj` with `__c11_atomic_fetch_*`, `StdAtomicObj` with `std::atomic<int>`, and three intrusive smart-pointer variants whose destructors may `delete Ptr` when refcount drops to one; all test cases assert the remaining owner still keeps the pointee alive. Risk/study note: the analyzer must not take the deletion branch too aggressively through atomic/refcount logic.

## `sources/llvm-project/clang/test/Analysis/NewDelete-checker-test.cpp`
Large coverage test for `cplusplus.NewDelete` and leak checker behavior. It spans standard/global/placement/nothrow `new`, zero-sized allocations, use-after-delete in arguments/`this`, const-pointer escapes, uninitialized delete/free, simple `shared_ptr`-like ownership, double deletes, NTTP allocator/deallocator matching, union-contained `unique_ptr`, and mutually-exclusive bug/leak scenarios. Integration role is broad semantic regression coverage for C++ dynamic memory modeling.

## `sources/llvm-project/clang/test/Analysis/NewDelete-custom.cpp`
Test for custom global/class `operator new` overloads. All overloads route to `allocator(size)` or accept custom placement parameters, and the file expects no diagnostics to show that inlined/custom allocators are not confused with built-in leak/zero-allocation rules. Important knob is rerunning with `-analyzer-config c++-allocator-inlining=false`.

## `sources/llvm-project/clang/test/Analysis/NewDelete-path-notes.cpp`
Path-note test for `cplusplus.NewDelete` and `unix.Malloc`. It checks text/plist notes for a simple double delete and for `delete this` via `Odd::kill()`, verifying note sequencing like “Memory is allocated/released” and “Calling/Returning”. Integration role is diagnostic UX regression, not detection logic.

## `sources/llvm-project/clang/test/Analysis/NewDelete-sized-deallocation.cpp`
Regression for sized deallocation support, especially under `-fsized-deallocation` and with/without included system-header declarations. `leak()` should still leak, but `no_leak()` must not be misdiagnosed just because a sized `operator delete` exists. The test matrix also covers C++11/14/17 and inline allocator definitions.

## `sources/llvm-project/clang/test/Analysis/NewDelete-variadic.cpp`
Checks that custom variadic placement `operator new`/`new[]` are treated as non-owning placement forms. It defines `operator new(std::size_t, X, ...)` and corresponding array form, then expects no warnings on direct/operator syntax. Integration role is allocator classification by signature.

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR18394.cpp`
Small regression ensuring destructor loops do not cause spurious leaks. `A::~A()` loops calling `f()`, `error()` allocates then deletes `A`, and the file expects no diagnostics under aggressive graph trimming/loop limits. Study note: the bug was performance/state handling, not ownership semantics.

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR19102.cpp`
Leak-checker regression for constructor-call `new` expressions. It verifies which `new A2(...)` temporaries warn immediately versus cases where constructor arguments (`ps`, `*ps`, `&ps`) are treated as consuming/escaping raw memory, plus ordinary assigned allocations that should still leak. Important symbols are constructor overload variety and the distinction between immediate temporary consumption and retained pointer variables.

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks-PR60896.cpp`
Regression suite for smart-pointer ownership heuristics in the leak checker. It uses fake `unique_ptr`/`shared_ptr` types whose destructors intentionally do not free memory, relying on name-based ownership trust; tests cover temporaries, base-class fields, multiple by-value owning args, mixed raw/smart ownership, direct constructor escape, and a variadic smart-pointer constructor bounds case. Main risk is heuristic behavior: by design, class naming and field ownership patterns affect leak suppression.

## `sources/llvm-project/clang/test/Analysis/NewDeleteLeaks.cpp`
Focused tests for leak diagnostics and `NoOwnershipChangeVisitor` notes. It contrasts cases where memory is passed to functions that might free/deallocate/store it with cases where no such ownership intent exists, plus protobuf special-case escaping and symbol-lifetime reporting through lazy compound values. Integration role is both bug detection and note-generation policy validation across `cplusplus.NewDeleteLeaks` and `unix.Malloc`.

## `sources/llvm-project/clang/test/Analysis/OSAtomic_mac.c`
C regression for BodyFarm modeling of `OSAtomicCompareAndSwapPtrBarrier`. The redeclared function has an empty body, but tests expect the analyzer to use its synthetic model: one case verifies no crash on returning an uninitialized compare-and-swap target, another checks that the call returns true and stores `&x`. Study note: body farming should override user-provided stub bodies here.

## `sources/llvm-project/clang/test/Analysis/OSAtomic_mac.cpp`
C++ regressions for OSAtomic BodyFarm handling. `rdar9339920_test` ensures no crash when C++ introduces extra casts around `OSAtomicCompareAndSwapIntBarrier`, and `gh197211_*` verify that mismatched prototypes cause the analyzer to fall back gracefully instead of asserting while synthesizing bodies. Integration role is robustness against malformed or odd redeclarations.

## `sources/llvm-project/clang/test/Analysis/PR121201.cpp`
Crash regression involving templates, formatting machinery, lambdas, and loop unrolling. The key path is `formatter<bitset<N>>::writer::operator()` containing a `for (auto pos = N; pos > 0; --pos)` inside a templated callback used through `write_padded`. Purpose is simply “no crash” in a heavily-instantiated C++ pattern.

## `sources/llvm-project/clang/test/Analysis/PR12905.c`
Minimal smoke test. `t()` only calls `C()`, and the run line invokes the core checker with no expected diagnostics. Its role is likely a historical parser/control-flow regression placeholder.

## `sources/llvm-project/clang/test/Analysis/PR135665.cpp`
C++20 no-crash regression around pack-expanded `using F::operator()...` in an `overload` helper and CTAD. The constructed lambda accepts `const int*`, and the analyzer should handle the synthesized overload set cleanly. No semantic diagnostics are under test.

## `sources/llvm-project/clang/test/Analysis/PR24184.cpp`
Mixed regression and alpha-checker coverage for pointer arithmetic and cast-to-struct diagnostics. It contains old assertion-triggering code plus two explicit expected warnings: dangerous pointer arithmetic on non-arrays and casting a non-struct pointer to `ST*` then dereferencing fields. Integration role is robustness under exception-enabled C++ and tricky control/data flow.

## `sources/llvm-project/clang/test/Analysis/PR35418.cpp`
Regression for initialization tracking through assertions. `assert(width > 0)` makes `width` nonzero, then a branch initializes `base`; the analyzer should understand that `i % width == 0` is true when `i == 0`, so `base += 1` is safe. Purpose is to avoid a false uninitialized-use warning.

## `sources/llvm-project/clang/test/Analysis/PR38208.c`
Performance regression test for expression simplification. `foo` repeatedly swaps-ish values through chained `a += b; b -= a;` operations, formerly triggering a large slowdown. There are no expected diagnostics; the file exists to keep the analyzer fast.

## `sources/llvm-project/clang/test/Analysis/PR40625.cpp`
Regression for `core.CallAndMessage:ArgPointeeInitializedness=true`. `g` forwards an uninitialized array reference to `f(const int*)`, and the analyzer should warn that the first call argument points to uninitialized data. Important detail is array-to-pointer decay through a reference parameter.

## `sources/llvm-project/clang/test/Analysis/PR46264.cpp`
Crash regressions around pointer-to-member handling. `testCrash` and `testIndirectCrash` ensure checks like `if (ap)`/`if (cp)` don’t crash and still allow a null-deref warning on `x`; namespace `ns1` adds an implicit conversion to pointer-to-member used in a boolean context, with the actual warning being “Called C++ object pointer is uninitialized.” Integration role is safe symbolic treatment of member pointers, including anonymous union/struct members.

## `sources/llvm-project/clang/test/Analysis/PR47511.cpp`
No-crash regression for C++20 three-way comparison. It defines a minimal `std::strong_ordering` and evaluates `(0 <=> 0)`. The analyzer only needs to parse and model the construct without diagnostics.

## `sources/llvm-project/clang/test/Analysis/PR49490.cpp`
Path-explosion/performance regression using a perpetual loop and repeated `compare(get_global_toggle(), left/right)` calls. The helper `compare` has a branch to `oob_access()` that should remain unreachable under the tracked conditions, and the whole file expects no diagnostics. Integration role is stable reasoning under repeated boolean/value-object calls.

## `sources/llvm-project/clang/test/Analysis/PR49642.c`
No-crash regression for C under weak typing/implicit declarations and `unix.StdCLibraryFunctions`. It uses malformed-looking code (`typedef ssize_t; b;`) plus a `write` loop and a final `if (c && c)` comment-marked no-crash location. Purpose is analyzer resilience, not correctness checking.

## `sources/llvm-project/clang/test/Analysis/PR50268.c`
Very small no-crash regression with `eagerly-assume=true`. Arithmetic mutates `c`, compares it with `b`, and returns a ternary on `c`; prior issues likely involved signed/unsigned constraint handling. No diagnostics expected.

## `sources/llvm-project/clang/test/Analysis/PR57270.cpp`
Regression for symbolic reasoning around destructor side effects in array `new[]/delete[]`. `memset` makes `x` symbolic-ish, `new S[x]`/`delete[]` runs destructors that affect static `S::a`, and the test checks the exact symbolic dump/explanation. Integration role is precise provenance reporting for values derived from implicit destructors.

## `sources/llvm-project/clang/test/Analysis/PR60412.cpp`
Unreachable-code regression involving destructors of aggregate temporaries. `foo()` creates a local struct containing two `Test` members and returns `1`; `main()` branches on `foo()`, and the analyzer must not mis-mark that branch unreachable. Focus is CFG/cleanup handling.

## `sources/llvm-project/clang/test/Analysis/PR7218.c`
Simple undefined-value test. `PR7218` writes `buf[0]` and returns uninitialized `buf[1]`, expecting a core warning about garbage value returned to caller. Useful as a baseline for stack-element initialization tracking.

## `sources/llvm-project/clang/test/Analysis/PR9741.cpp`
Front-end `-Wuninitialized` smoke test, not a static-analyzer check. It exercises range-for over a local array with an unrelated `unsigned int u`, expecting no diagnostics. Integration role is compilation/parsing stability for C++11 constructs in this test area.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary-bad-array.json`
Negative SSAF TU-summary input for PointerFlow. `entity_summary.PointerFlow` is an array, but its first top-level element is malformed relative to expected edge-list structure. Purpose is deserializer error coverage for TU summaries.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary-bad-summary.json`
Negative PointerFlow TU-summary where `"PointerFlow": {}` is the wrong JSON type. Integration role is format validation of per-entity summary payloads.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary-no-key.json`
Negative PointerFlow TU-summary missing the expected `"PointerFlow"` key inside `entity_summary`, replaced by `"NoPointerFlow"`. This checks strict key matching between summary name and payload schema.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/tu-summary.json`
Valid TU summary for PointerFlow. It contains `id_table`, linkage metadata, compilation-unit namespace, and per-entity `PointerFlow` relations encoded as arrays of `{"@": id}, level` pairs. Study note: entity names are disambiguated with `suffix` rather than namespaces here.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result-bad-edges.json`
Negative WPA result for PointerFlow. A valid entity id object is followed by `"not-an-array"` instead of an edge list, testing result-pair structure validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result-bad-id.json`
Negative WPA result with malformed entity identifier: `"not-an-object"` instead of `{"@": n}`. This isolates id-reference parsing failure.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result-empty.json`
Edge-case WPA result with an empty `PointerFlowAnalysisResult` array. It should parse as a valid empty result set, useful for zero-entity handling.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result-no-key.json`
Negative WPA result where the expected key `PointerFlowAnalysisResult` is replaced by `WrongKey`. Purpose is strict schema-key enforcement.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result-odd-count.json`
Negative WPA result containing only one element in the alternating id/result sequence. It tests detection of odd-length result arrays.

## `sources/llvm-project/clang/test/Analysis/Scalable/PointerFlow/Inputs/wpa-result.json`
Valid PointerFlow WPA result. It maps function/entity ids in a link-unit namespace to nested arrays of pointer-flow edges with integer levels, demonstrating the serialized whole-program format that corresponding negative tests deform.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary-bad-element.json`
Negative TU-summary for UnsafeBufferUsage. The `UnsafeBuffers` array contains scalar `42` instead of `[entity-ref, ptr-level]`. Purpose is element-shape validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary-bad-ptr-level.json`
Negative UnsafeBufferUsage TU-summary where the pointer level is `"not-an-integer"`. This specifically tests typed parsing of the second tuple element.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary-no-key.json`
Negative TU-summary missing the required `UnsafeBuffers` key, replaced by `NotUnsafeBuffers`. It parallels the PointerFlow missing-key test.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/tu-summary.json`
Valid UnsafeBufferUsage TU-summary. It records per-entity unsafe buffer facts as repeated `[{"@": id}, ptrLevel]` entries, alongside `id_table`, linkage, and compilation-unit namespace. Study note: repeated entity ids with different pointer levels are expected and meaningful.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result-bad-epls.json`
Negative WPA result for UnsafeBufferUsage with `"not-an-array"` instead of the expected exposure/level list after an entity id. It is the UnsafeBufferUsage analogue of bad-edge-list validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result-bad-id.json`
Negative UnsafeBufferUsage WPA result with malformed entity id representation. Purpose is reference-object parsing failure coverage.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result-empty.json`
Valid empty WPA result for UnsafeBufferUsage. It exercises zero-result handling in the whole-program deserializer.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result-no-key.json`
Negative WPA result with `WrongKey` instead of `UnsafeBufferUsageAnalysisResult`. This validates schema dispatch by result key.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result-odd-count.json`
Negative WPA result with an odd number of alternating entries. Integration role is structural validation of result arrays.

## `sources/llvm-project/clang/test/Analysis/Scalable/UnsafeBufferUsage/Inputs/wpa-result.json`
Valid UnsafeBufferUsage WPA result. It maps link-unit entity ids to arrays of `[entity-ref, ptr-level]` tuples and serves as the golden shape for surrounding malformed fixtures.

## `sources/llvm-project/clang/test/Analysis/Scalable/call-graph.cpp`
Split-file based SSAF extraction test for `CallGraph` summaries. It compiles `caller.cpp` and `polymorphic.cpp` separately with `--ssaf-extract-summaries=CallGraph`, then `FileCheck`s fields like `pretty_name`, `def`, `direct_callees`, and `virtual_callees`. Integration role is end-to-end extractor validation for both direct and virtual calls.

## `sources/llvm-project/clang/test/Analysis/Scalable/command-line-interface.cpp`
CLI diagnostics test for SSAF flags on both driver and cc1. It verifies error strings for malformed `--ssaf-tu-summary-file`, unknown formats, missing extractors, and unknown extractor names. Important configuration is `FileCheck` prefix reuse via `%{filecheck}`.

## `sources/llvm-project/clang/test/Analysis/Scalable/downgradable-errors.cpp`
Diagnostic policy test for SSAF warnings/errors. The same bad `--ssaf-tu-summary-file=foobar` input is expected as an error by default, a warning under `-Wno-error=scalable-static-analysis-framework`, and fully silenced under `-Wno-scalable-static-analysis-framework`. Integration role is warning-group plumbing.

## `sources/llvm-project/clang/test/Analysis/Scalable/extraction-works-alongside-compilation.cpp`
Asserts that SSAF extraction does not prematurely clear the AST during codegen. The run lines compare debug-only `codegenaction` output with and without extraction enabled, expecting “Clearing AST” only without extraction. This is a pipeline-integration regression, not a semantic analysis test.

## `sources/llvm-project/clang/test/Analysis/Scalable/help.cpp`
Help-text and feature-listing test for SSAF CLI. It checks `--help` output for the extractor/format flags and validates `--ssaf-list-extractors` and `--ssaf-list-formats` on the driver. Study note: comments explicitly record that the list flags do not yet work on `clang_cc1`.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Inputs/lu-corrupt.json`
Intentionally corrupt JSON input for `clang-ssaf-analyzer`. Purpose is parser failure handling, not schema validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Inputs/lu-tags-only.json`
Minimal valid link-unit input containing only `TagsEntitySummary`. It defines one external entity with tags `important` and `public`, useful for analyzer behavior when only one summary family is present.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Inputs/lu-wrong-type.json`
Top-level wrong-type input (`[1, 2, 3]`) for `clang-ssaf-analyzer`. It checks rejection before deeper field parsing.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Inputs/lu.json`
Primary valid link-unit input for the SSAF analyzer example plugin. It carries `TagsEntitySummary` and `PairsEntitySummary` across three external functions `foo`, `bar`, `baz`, with link-unit namespace `test.exe`. Integration role is the source dataset from which the analyzer plugin should produce aggregated outputs.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/all.json`
Expected combined analyzer output for `lu.json`. It includes three result kinds: `PairsAnalysisResult` with per-entity counts, `TagsAnalysisResult` with deduplicated/sorted tags, and `TagsPairsAnalysisResult` with aggregate counts. Study note: ids are reordered relative to input, so consumers must key by `id_table`, not array position.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/both.json`
Expected output when only the `PairsAnalysisResult` and `TagsAnalysisResult` are requested. It omits the aggregate `TagsPairsAnalysisResult`, testing partial-result selection.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/pairs.json`
Expected output containing only `PairsAnalysisResult`. Integration role is per-analysis filtering validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/Outputs/tags.json`
Expected output containing only `TagsAnalysisResult`. It validates independent emission of tag aggregation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-analyzer/lit.local.cfg`
Local lit configuration that injects `%clang-ssaf-analyzer-with-plugin`. It loads `SSAFExamplePlugin` from LLVM’s shared-library dir, providing the plugin-backed analyzer binary used by these tests.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/invalid-direct-callee-element.json`
Negative CallGraph TU-summary where `direct_callees` contains scalar `42` instead of entity references. Purpose is element-type validation for direct callees.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/invalid-direct-callee-id.json`
Negative CallGraph input where a callee ref has `{"@": "bad"}`. It tests typed entity-id parsing within callee lists.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-def-col.json`
Negative CallGraph summary with incomplete `def` metadata: `file` and `line` exist, `col` is missing. This validates required source-location fields.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-def-file.json`
Negative CallGraph summary whose `def` object is empty. It isolates missing file-path handling for definition metadata.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-def-line.json`
Negative CallGraph summary where `def.file` exists but `line` is missing. Another required-field validation case.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-def.json`
Negative CallGraph summary missing the whole `def` block. Since extractor output normally includes definition location, deserialization should reject it.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-direct-callees.json`
Negative CallGraph input missing `direct_callees`. It tests that even empty arrays must be present explicitly.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-pretty-name.json`
Negative CallGraph input with empty `entity_summary`. `pretty_name` is mandatory, so this is a basic required-field test.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/Inputs/CallGraph/missing-virtual-callees.json`
Negative CallGraph input where `virtual_callees` is omitted while `direct_callees` exists. Purpose is required-field validation for both callee categories.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/duplicate-analysis-name.json`
Negative WPA suite input containing two results with the same `analysis_name` (`TagsAnalysisResult`). It checks duplicate-result-name rejection.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/missing-results.json`
Negative top-level WPA input that lacks the `results` array entirely. Integration role is top-level schema validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/pairs-result-bad-count.json`
Negative `PairsAnalysisResult` fixture where one `pair_counts` entry has `"count": "not-an-int"`. This tests numeric field typing inside otherwise valid objects.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/pairs-result-bad-pair-counts.json`
Negative result where `pair_counts` is `"not-an-array"`. It targets container-type validation for the pairs analysis schema.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/pairs-result-entry-not-object.json`
Negative pairs-result input where one array entry is the scalar `"not-an-object"`. Purpose is per-entry object-shape enforcement.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/pairs-result-missing-entity-id.json`
Negative pairs-result input with a `pair_counts` entry missing `entity_id`. It verifies required field enforcement inside aggregate results.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-analysis-name-not-string.json`
Negative result entry where `analysis_name` is numeric `42`. This checks dispatch metadata typing before result-body parsing.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-deserializer-error.json`
Mixed-result negative fixture where earlier results are valid but `TagsAnalysisResult` finally has `"tags": "not-an-array"`. It exercises orderly failure when one result in a batch fails deserialization.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-missing-analysis-name.json`
Negative result entry missing `analysis_name`. This is a required-dispatch-field test.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-missing-result-field.json`
Negative batch where a `PairsAnalysisResult` entry omits `result`. Integration role is required payload presence validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-no-format-info.json`
Negative input using unregistered `analysis_name: UnregisteredAnalysis`. It tests error reporting when no serializer/deserializer metadata exists for a requested analysis.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-not-object.json`
Negative top-level `results` array containing the scalar `"invalid"`. Purpose is result-entry object-shape validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/result-entry-result-not-object.json`
Negative batch where `PairsAnalysisResult.result` is `"not_an_object"` instead of an object. Other valid results ahead of it ensure the failure is localized to one entry.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/results-not-array.json`
Negative top-level WPA input with `results: {}` instead of an array. It tests the first structural expectation after `id_table`.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/rt-all-results.json`
Valid WPA result set combining `PairsAnalysisResult`, `TagsAnalysisResult`, and `TagsPairsAnalysisResult`. It is a round-trip/reference fixture for full multi-analysis serialization.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/rt-empty.json`
Valid empty WPA result file. Integration role is round-trip handling of the degenerate no-results case.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/rt-multiple-results.json`
Valid WPA result file with two analyses (`PairsAnalysisResult`, `TagsAnalysisResult`) and one entity id. It tests partial multi-result round-trip behavior.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/tags-result-bad-element.json`
Negative `TagsAnalysisResult` where the `tags` array contains numeric `42`. This validates per-tag element typing.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/tags-result-missing-tags.json`
Negative batch where `TagsAnalysisResult.result` omits the `tags` field. It is the tags-schema required-field analogue of the pairs/tagspairs tests.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/tagspairs-result-bad-field-type.json`
Negative `TagsPairsAnalysisResult` with `"unique_tag_count": "not-a-number"`. Purpose is numeric field validation within aggregate result objects.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/WPASuite/Inputs/tagspairs-result-missing-field.json`
Negative `TagsPairsAnalysisResult` missing `max_pairs_per_entity`. This checks that all aggregate counters are required.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-format/lit.local.cfg`
Local lit configuration for format tests. It defines `%clang-ssaf-format-with-plugin` by loading `SSAFExamplePlugin`, enabling custom schema/result format tests against the plugin.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-1.json`
Valid TU summary input for the SSAF linker. It models six entities across `Analysis1` and `Analysis2`, with mixed `External`, `Internal`, and `None` linkage and cross-references that the linker must preserve or namespace-adjust. Study note: `shared_*` names are designed to collide across TUs to test linkage rules.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-2.json`
Second valid TU linker input, structurally parallel to `tu-1.json` but with different local graphs. Its role is to verify merging behavior for externally linked shared entities while keeping internal/none-linkage entities TU-scoped.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-empty.json`
Valid empty TU summary for linker tests. It checks that the linker can emit an empty link unit cleanly.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-invalid-entity-id-multikey.json`
Negative linker input where an entity reference object contains both `"@"` and `"extra"`. This tests strict single-key entity-ref validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-invalid-entity-id-ref.json`
Negative linker input with an out-of-range entity reference `{"@": 99}`. It covers bad-reference resolution after syntactic parsing succeeds.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-invalid-entity-id-value.json`
Negative linker input where the entity-ref value is `"not-a-number"`. Purpose is numeric id type validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-malformed.json`
Intentionally malformed JSON for linker error handling. It should fail before any schema logic.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Inputs/tu-missing-fields.json`
Negative linker input containing only `tu_namespace`. It omits `id_table`, `linkage_table`, and `data`, exercising required-top-level-field validation.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Outputs/lu-1+2.json`
Expected merged link-unit output for combining `tu-1.json` and `tu-2.json`. Externally linked `shared_ext` collapses to one entity in `lu_namespace`, while internal/none-linkage entities are duplicated and namespaced by original compilation unit; both `Analysis1` and `Analysis2` summaries are rewritten to the new ids. This is the key golden file for linker semantics.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Outputs/lu-1.json`
Expected linker output for a link unit built only from `tu-1.json`. It mostly re-namespaces entities into `lu-1`, adding compilation-unit namespaces for internal/none-linkage names. Useful baseline before two-TU merging.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Outputs/lu-2.json`
Expected single-input linker output for `tu-2.json`, analogous to `lu-1.json`. It confirms the same namespacing/linkage rules on a different graph.

## `sources/llvm-project/clang/test/Analysis/Scalable/ssaf-linker/Outputs/lu-empty.json`
Expected output for linking an empty TU set/input. It contains empty `data`, `id_table`, and `linkage_table`, plus only the `lu_namespace`.

## `sources/llvm-project/clang/test/Analysis/SpecialFunctionsCFError.cpp`
Checker test for `osx.coreFoundation.CFError` special functions. Constructors and placement-like `operator delete` overloads that accept `CFErrorRef*` should not warn, but a callable `operator()(CFErrorRef*)` should, because a CFError-producing API conventionally needs a non-void result to signal failure. Integration role is API-convention diagnostics, not memory modeling.

## `sources/llvm-project/clang/test/Analysis/_Bool-increment-decrement.c`
Behavioral test for `_Bool` normalization under increment/decrement. It uses `clang_analyzer_eval` to confirm assignments from nonzero values become `1`, `b++` saturates to `1`, and decrement flips between `0` and `1` per C boolean conversion rules. Study note: this file is about symbolic value semantics, not parser correctness.
