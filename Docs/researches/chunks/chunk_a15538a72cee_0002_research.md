# Chunk Research: chunk_a15538a72cee_0002

Source path: `sources/rust-bindgen/bindgen-tests/tests/stylo.hpp`
Line range: 9166-19844

## Scope

This chunk is a middle slice of the preprocessed Stylo C++ test header used by rust-bindgen. It starts inside the `nsresult` error-code alias list generated from Mozilla `ErrorList.h`, completes the visible `nsError.h` helper section, and then expands a large dependency chain from Mozilla support headers, glibc headers, pthread/signal/time declarations, and libstdc++ 6.3.1 headers.

The chunk is not a standalone translation unit. It begins after declarations opened in an earlier chunk and ends inside libstdc++ `bits/stl_function.h`, in the middle of the `std::binary_negate` class. Its purpose in the full file is to expose the C++/system type surface that bindgen must parse before later Stylo-specific declarations.

Major visible source-line regions are:

- Mozilla `ErrorList.h` and `nsError.h`: `nsresult` aliases, failure/severity/module/code helpers, and `NS_ErrorAccordingToNSPR`.
- Mozilla `nscore.h`, `nsTraceRefcnt.h`, and `mozilla/Assertions.h`: refcount typedefs, stack/statistics hooks, crash-reason state, assertion and crash reporting declarations.
- System C/POSIX headers: `stdlib.h`, `signal.h`, `siginfo.h`, `sigcontext.h`, `ucontext.h`, `sched.h`, `time.h`, and `pthread.h`.
- Mozilla ownership and utility templates: `mozilla::Move`, `mozilla::Forward`, `already_AddRefed`, `RefPtr`, `Pair`, `UniquePtr`, `MakeAndAddRef`, `MakeUnique`, `nsTArray` forward declarations, and alignment helpers.
- libstdc++ iterator/string/ios support: iterator traits and adapters, pointer traits, stream/string forward declarations, wide-character imports, position types, allocator support, ostream insertion helpers, and function-object templates.

## APIs And Data Defined

- The opening section continues the `nsresult` enumeration-style alias API, mapping names such as XPCOM, CSP, SRI, CMS, DOM, content, image, XBL, XPath, XSLT, plugin, storage, schema, editor, range, URI-loader, modules, and layout error constants to `nsresult::...` values. The enum body and earlier aliases are outside this chunk.
- `NS_FAILED_impl(nsresult)` returns the high severity bit of an `nsresult` as a `uint32_t`; `NS_ERROR_GET_CODE`, `NS_ERROR_GET_MODULE`, and `NS_ERROR_GET_SEVERITY` decode the low 16-bit code, module id, and high severity bit. Static assertions require `nsresult` to be unsigned and 32 bits.
- `NS_ErrorAccordingToNSPR()` is declared as an external function that converts the current NSPR error state into an `nsresult`; its implementation is outside this preprocessed header.
- `nsrefcnt` is typedefed from `MozRefCountType`. `nsTraceRefcnt` declares static lifecycle/diagnostic APIs: `Shutdown`, `DumpStatistics`, `ResetStatistics`, `WalkTheStack`, and `SetActivityIsLegal`.
- `NS_MeanAndStdDev` is declared as an `extern "C"` statistics helper taking sums and output pointers.
- `gMozCrashReason` is declared as a weak exported `const char*`, and `AnnotateMozCrashReason` assigns that global pointer. `MOZ_ReportAssertionFailure` and `MOZ_ReportCrash` are static cold noinline helpers that print to `stderr`, call `nsTraceRefcnt::WalkTheStack`, and flush. Weak exported noreturn declarations for `MOZ_CrashOOL` and `MOZ_CrashPrintf` are visible.
- `mozilla::detail::AssertionConditionType<T>` validates assertion operands at compile time using `RemoveReference`, `IsArray`, `IsFunction`, and `IsFloatingPoint`.
- `mozilla::Move`, `mozilla::Forward`, and `mozilla::Swap` provide Mozilla-local move/forward/swap primitives. They depend on type traits defined before this chunk.
- `already_AddRefed<T>` is a move-only transfer wrapper around a raw `T*`. Its `take()` method returns the raw pointer and nulls internal state; `downcast<U>()` transfers ownership after a `static_cast`; copy operations are deleted.
- `mozilla::RefPtrTraits<U>` expects `U` to provide `AddRef()` and `Release()`. `RefPtr<T>` is a reference-counting smart pointer with copy/move construction, assignment from raw pointers and `already_AddRefed`, `forget()`, `getter_AddRefs`, comparisons with other `RefPtr`s/raw pointers/null, dereference/member access, cycle-collection hooks, and `do_AddRef`.
- `mozilla::MakeAndAddRef<T>(Args&&...)` constructs `T`, wraps it in `RefPtr`, and returns an `already_AddRefed<T>`.
- `mozilla::Pair<A, B>` uses `detail::PairHelper` with empty-base optimization variants selected by `IsEmpty` and `IsBaseOf`; it exposes `first()`, `second()`, move/copy assignment, `swap`, and `MakePair`.
- `mozilla::UniquePtr<T, D>` and `mozilla::UniquePtr<T[], D>` implement move-only unique ownership with custom deleters, `release`, `reset`, `swap`, pointer/null comparisons, `DefaultDelete`, and `MakeUnique`. The single-object form allows convertible moves; the array form deletes unsafe pointer conversions and known-bound `MakeUnique`.
- `nsTArray`, `FallibleTArray`, `AutoTArray`, and `InfallibleTArray` are only forward-declared/aliased in this chunk.
- `mozilla::AlignmentFinder`, `AlignedElem<1|2|4|8|16>`, and `AlignedStorage2<T>` expose alignment and uninitialized-storage helpers.
- POSIX/glibc declarations include signal structures and constants, `sigaction`, `sigcontext`, `ucontext_t`, scheduler CPU-set helpers, time APIs, pthread types, mutex/rwlock/condition/spin/barrier/key APIs, and libstdc++ weak `__gthread_*` wrappers over pthread functions.
- libstdc++ declarations include iterator category tags, `std::iterator`, `iterator_traits`, `distance`, `advance`, `next`, `prev`, `reverse_iterator`, insert iterators, `__gnu_cxx::__normal_iterator`, `move_iterator`, string/stream forward declarations and typedefs, wide-character imports, `std::fpos`, allocator/new-allocator support, ostream insertion helpers, and arithmetic/comparison/logical/bitwise functors from `std::plus` through the start of `std::binary_negate`.

## Control Flow

Most of the chunk is declarations and inline/template helper bodies. Runtime control flow appears only inside small inline functions and template methods:

- `NS_FAILED_impl` and the `NS_ERROR_GET_*` helpers perform bit extraction from `nsresult`.
- Assertion and crash helpers print formatted diagnostics, ask `nsTraceRefcnt` to walk the stack, and flush `stderr`; the real crash path is deferred to weak out-of-line functions declared here.
- `RefPtr` centralizes ownership transitions in `assign_with_AddRef` and `assign_assuming_AddRef`: addref the incoming pointer when needed, swap assignment state, then release the previous pointer. Destructors release non-null pointers.
- `already_AddRefed::take`, `RefPtr::forget`, and `UniquePtr::release` are transfer points that null internal storage after exposing a raw pointer.
- `UniquePtr::reset` stores the new pointer first and then invokes the deleter on the old pointer if non-null. Destructors call `reset(nullptr)`.
- `PairHelper` variants route storage through either member fields or private base classes, but expose uniform `first`, `second`, and `swap` behavior.
- Iterator helpers dispatch by iterator category: `distance` calls a linear loop for input iterators or subtraction for random-access iterators; `advance` increments/decrements or does `+=` based on category.
- POSIX and pthread functions are declarations only, while `__gthread_*` inline wrappers call weak pthread symbols when threading is active and otherwise return default/no-op results.
- Standard functors simply forward to built-in operators such as `+`, `-`, `==`, `&&`, `|`, and `~`; transparent `void` specializations forward operands with `std::forward`.

## State And Data Effects

- The chunk introduces one visible mutable global handle, `gMozCrashReason`, through a weak external declaration. `AnnotateMozCrashReason` writes the pointer value directly.
- `RefPtr<T>` stores one raw pointer, mutates it on assignment/forget/swap, and changes referent reference counts by calling `T::AddRef()` and `T::Release()` through traits.
- `already_AddRefed<T>` stores one raw pointer and deliberately represents a transient ownership handoff; after `take()` or `downcast()` its internal pointer is null.
- `UniquePtr<T, D>` stores a pointer and deleter in a `Pair`. It owns deletion of the pointed-to object or array when reset/destructed unless ownership has been released.
- `RefPtrGetterAddRefs` exposes a mutable `T**`/`void**` view into `RefPtr` storage after clearing the old value; callers are expected to pass it to out-parameter APIs that return an already-addrefed pointer.
- `AlignedStorage2<T>` provides raw byte storage and casts to `T*`, but does not construct or destroy `T`.
- POSIX structs (`siginfo_t`, `sigaction`, `ucontext_t`, `pthread_*` types, `timespec`, `tm`, `timex`) define ABI state layouts used by external system calls; this chunk does not mutate those states itself.
- libstdc++ iterator and allocator helpers carry lightweight pointer, iterator, offset, state, or allocator objects and mutate them through normal iterator arithmetic, assignment, insertion, construction, and destruction operations.

## Dependencies

- Earlier chunks must define the start of the `nsresult` type/enum, all preceding error aliases, core integer aliases, `MozRefCountType`, `FILE`, `uint8_t`, `uint16_t`, `uint32_t`, and Mozilla type traits such as `RemoveReference`, `RemoveCV`, `RemoveExtent`, `IsArray`, `IsFunction`, `IsFloatingPoint`, `IsLvalueReference`, `IsEmpty`, `IsBaseOf`, `IsPointer`, `IsReference`, `IsConvertible`, `IsSame`, `IntegralConstant`, `Conditional`, and `EnableIf`.
- `nsTraceRefcnt` methods, `NS_ErrorAccordingToNSPR`, `NS_MeanAndStdDev`, `MOZ_CrashOOL`, and `MOZ_CrashPrintf` are only declared here; their implementations are external to this chunk.
- `RefPtr<T>` depends on referent classes exposing `AddRef()` and `Release()`, plus external `nsCOMPtr_helper`, `mozilla::OwningNonNull`, `mozilla::StaticRefPtr`, and cycle-collection APIs for some declared constructors/assignments/traversal hooks.
- System declarations depend on glibc and Linux ABI headers for types such as `__pid_t`, `__uid_t`, `__sigset_t`, `pthread_t`, `pthread_attr_t`, `clockid_t`, `timer_t`, and locale/time/scheduler structures.
- libstdc++ declarations depend on C++ standard-library machinery from earlier includes, including `std::forward`, `std::move`, `std::addressof`, `std::enable_if`, `std::conditional`, type traits, exception helpers, and stream/string forward declarations.
- The full bindgen test depends on clang/GCC preprocessor line markers and attributes such as `weak`, `visibility`, `cold`, `noreturn`, `noinline`, `format`, `nonnull`, `aligned`, and `deprecated` being parsed consistently.

## Risks And Invariants

- This chunk is generated/preprocessed C++ and should not be hand-edited casually. Small changes to declarations can affect bindgen output, even when no application code changes.
- The requested range is syntactically incomplete at both ends: it starts in an open `nsresult` alias list and ends inside `std::binary_negate`. Parsers or research merge steps must combine neighboring chunks before making whole-file conclusions.
- `nsresult` helpers assume a 32-bit unsigned representation with the high bit as severity, low 16 bits as code, and middle bits as module. Any change to `nsresult` width or signedness breaks these helpers.
- `RefPtr` correctness depends on reference-count discipline. Assigning raw pointers that are not compatible with `AddRef`/`Release`, double-taking `already_AddRefed`, or using `StartAssignment` without honoring the already-addrefed out-param convention can leak or prematurely release objects.
- `RefPtr` const handling deliberately casts away const in `ConstRemovingRefPtrTraits<const U>` so that refcount methods can be called. Bindings must preserve that API shape without assuming referent immutability.
- `UniquePtr` deleter and pointer-type selection depend on SFINAE/type-trait behavior. Misparsing deleted overloads, custom `D::pointer`, or reference deleters can produce unsound bindings.
- `Pair` uses private inheritance for empty-base optimization. Layout-sensitive consumers must account for EBO and not assume both elements are direct data members.
- POSIX/glibc structs are ABI-sensitive. Regenerating this preprocessed test on a different distro, compiler, libc, architecture, or header version can change layouts and declarations.
- Weak pthread and crash-symbol declarations may legally be null or supplied by external linkage. Static analysis should not treat them as ordinary required definitions.
- libstdc++ headers expose many implementation-reserved names (`__*`, `_M_*`, `_Tp`, `_Iterator`) that are intentionally part of the preprocessed parse surface but not stable public application APIs.

## Unresolved Cross-Chunk References

- The enum/type context for the initial `nsresult` aliases is before line 9166; the alias list itself closes near the beginning of this chunk, but the full error namespace and earlier constants are outside the range.
- The implementation and downstream uses of `NS_ErrorAccordingToNSPR`, `nsTraceRefcnt`, crash reporting, and cycle collection are outside this chunk.
- Mozilla type traits used throughout `Assertions.h`, `Move.h`, `Pair.h`, and `UniquePtr.h` are referenced but mostly defined in earlier chunks.
- The rest of `nsTArray.h` after the visible forward declarations continues beyond this range through standard library includes and later Mozilla array implementation details.
- The chunk ends before completing `std::binary_negate`, `std::not2`, the rest of `bits/stl_function.h`, and any subsequent headers pulled in by `string`, `ios`, or the original Stylo test.
- Later Stylo-specific binding declarations that consume these support types are not visible here, so this chunk alone cannot determine final bindgen expectations for style structs, Servo binding types, or generated Rust layout tests.
