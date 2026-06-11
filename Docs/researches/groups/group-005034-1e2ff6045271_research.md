## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-ptr.cpp`
Purpose: lit test for `alpha.webkit.UncheckedCallArgsChecker`, exercising unchecked `CheckedObj*`/reference arguments across free functions, methods, operators, default args, casts, conditionals, and explicit temporaries.  
Key symbols/deps: `provide`, `consume_refcntbl`, `CheckedPtr`, `CheckedRef`, `[[clang::suppress]]`, `expected-warning`; integration role is broad behavioral coverage, with study focus on guardian propagation vs. raw extraction and risks around hidden `this`, defaulted params, and cast chains.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked-return-value.cpp`
Purpose: negative test showing checked/protected return values can safely feed another call without diagnostics.  
Key symbols/deps: `RefPtr<Object> object()`, `RefPtr<Checkable> protectedTargetObject()`, `obj->someFunction(*protectedTargetObject())`; this is a regression guard for temporary `RefPtr` protection through an `if (RefPtr obj = ...)` initializer.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-checked.cpp`
Purpose: smaller `UncheckedCallArgsChecker` suite covering raw-return warnings, checked wrappers (`CheckedPtr`, `CheckedRef`), member access, default arguments, checked assignment, and move-only rvalue forwarding.  
Key symbols/deps: `makeObj`, `makeObjChecked`, `WrapperObj`, `std::move`, `WTF::move`; study note is that the file distinguishes safe extraction from checked guardians from unsafe direct/raw/member-origin uses.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-counted-const-member.cpp`
Purpose: `alpha.webkit.UncountedCallArgsChecker` test for const-member guardians vs mutable members in `RefPtr`, `Ref`, `std::unique_ptr`, and `UniqueRef` holders.  
Key symbols/deps: `m_obj1`/`m_obj2` constness split, `ensureObj3/4/5`, `expected-warning` on mutable or path-sensitive unsafe returns; integration role is modeling whether member storage itself protects `this`-argument calls, with risk around helper methods that may return aliases to nested objects.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-loop-init-opaque-value.cpp`
Purpose: regression for `UncountedCallArgsChecker` around loop-generated opaque values in synthesized `operator==` over trivial vs non-trivial element arrays.  
Key symbols/deps: `Obj<T,N>::operator==`, `Component::isEqual`, `isNonTrivialEqual`, `provide()->isNonTrivialEqual(*other)`; study note is that trivial float arrays are accepted while non-trivial copy/comparison paths should still mark unsafe `this`.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-protected-return-value.cpp`
Purpose: counted analogue of the checked-return-value test, expecting no diagnostics when a protected `RefPtr` return is dereferenced into another call.  
Key symbols/deps: `RefPtr<Object>`, `RefPtr<RefCounted>`, `obj->someFunction(*protectedTargetObject())`; this guards against false positives in common WebKit protection idioms.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-regression-traverse-decl-crash.cpp`
Purpose: crash-only regression ensuring the checker handles a partial specialization declaration without diagnostics.  
Key symbols/deps: `template <class Class> struct T;` and `template <template <class> class Class, class Type> struct T<Class<Type>>`; integration role is AST traversal robustness, not semantic warning coverage.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-safe-functions.cpp`
Purpose: verifies checker-specific allowlists/annotations for safe pointer-conversion helpers and benign sinks.  
Key symbols/deps: `dynamicDowncast`, `checkedDowncast`, `uncheckedDowncast`, `[[clang::annotate_type("webkit.pointerconversion")]]`, `toString`; study note is that annotation-based exemptions are intentionally narrow, and unannotated `badCastFunction` still warns.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args-wtf-containers.cpp`
Purpose: large counted-call test for common WTF string/container APIs whose internal ownership patterns should or should not protect call arguments.  
Key symbols/deps: mock `WTF::StringImpl`, `String`, `HashSet`, `HashMap`, `WeakHashSet`, `Vector`; integration role is container-specific heuristic coverage, with warnings concentrated on mutating operations like `remove`/`add` where lifetime side effects matter.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/call-args.cpp`
Purpose: main `alpha.webkit.UncountedCallArgsChecker` coverage file spanning raw counted pointers, refs, casts, default args, operators, member calls, function pointers, weak pointers, explicit constructors, and guardian wrappers.  
Key symbols/deps: `Ref`, `RefPtr`, `WeakPtr`, `provide`, `consume_refcntbl`, `[[clang::suppress]]`; study notes should track three patterns: guarded extraction is safe in narrow scopes, hidden `this`/operator arguments need correct attribution, and any path that can mutate or bypass guardians is expected to warn.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/implicit-cast-to-base-class-with-deref-in-superclass.cpp`
Purpose: negative test for passing a `Ref<SubEvent>` into a `Base&` parameter through inheritance.  
Key symbols/deps: `Base::ref/deref`, `Event`, `SubEvent::create`, `someFunction(Base&)`; integration role is ensuring implicit upcast plus `Ref` conversion is recognized as protected.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/local-vars-checked-const-member.cpp`
Purpose: `alpha.webkit.UncheckedLocalVarsChecker` test for locals derived from const vs mutable checked members and `unique_ptr` members.  
Key symbols/deps: `CheckedPtr`, `CheckedRef`, `ensureObj3/4/5`, `auto* obj = m_obj.get()`; study note is that the checker treats const guardian members as safe sources but warns on mutable members or helper paths that may expose unstable aliases.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/local-vars-counted-const-member.cpp`
Purpose: counted counterpart to the previous file for `RefPtr`, `Ref`, and `unique_ptr` member extraction into locals.  
Key symbols/deps: `RefPtr<RefCountable>`, `Ref<RefCountable>`, `ensureObj3/4/5`; integration role is path-sensitive local-variable lifetime checking rather than call-site checking.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/member-function-pointer-crash.cpp`
Purpose: crash regression for `UncountedLocalVarsChecker` involving pointers produced through pointer-to-member invocation.  
Key symbols/deps: `FillLayersPropertyWrapper::LayersGetter`, `(from.*m_layersGetter)()`, `fromLayer`; risk/study note is correct handling of member-function-pointer syntax while still warning on the resulting uncounted local.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/memory-unsafe-cast.cpp`
Purpose: dedicated `alpha.webkit.MemoryUnsafeCastChecker` suite for unsafe downcasts and unrelated-type casts across pointers, references, templates, macros, dynamic casts, structs, and CRTP/self-casts.  
Key symbols/deps: `static_cast`, `reinterpret_cast`, C-style casts, `downcast_ref/downcast_ptr` with `[[clang::suppress]]`, macro wrappers; study note is the checker distinguishes safe upcasts/self-casts/CRTP `this` casts from unsafe base-to-derived or sibling reinterpretations.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/mock-system-header.h`
Purpose: fake system header used to suppress diagnostics in system context and provide small templates/APIs used by WebKit checker tests.  
Key symbols/deps: `#pragma clang system_header`, `callMethod`, `localVar`, `MemberVariable`, minimal `os_log_*` and Objective-C bridge declarations; integration role is to model system-header behavior and APIs that analyzers should treat specially or ignore.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/mock-types.h`
Purpose: core mock type environment for WebKit checker tests, modeling ownership, ref-counting, checked pointers, weak pointers, and move helpers.  
Key symbols/deps: minimal `std::move/exchange/unique_ptr`, `Ref`, `RefPtr`, `CheckedRef`, `CheckedPtr`, `RefCountable`, `CheckedObj`, `RefCountableAndCheckable`, `UniqueRef`, `CanMakeWeakPtr`, `WeakPtr`; this file defines the semantic substrate every test depends on, so study it first to understand which operations increment/decrement ownership or checked counts and which APIs expose raw pointers.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/nodelete-annotation.cpp`
Purpose: exhaustive `alpha.webkit.NoDeleteChecker` suite for `[[clang::annotate_type("webkit.nodelete")]]` on functions/methods/virtuals/templates.  
Key symbols/deps: unsafe operations include `delete`, `delete[]`, `operator delete`, ref-counted temporaries/params, `RefPtr` moves, container shrinking, and annotated overrides; integration role is validating that annotated code cannot directly or indirectly trigger destruction, with `[[clang::suppress]]` and known-safe APIs as escape hatches.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/objc-mock-types.h`
Purpose: Objective-C/CF mock type universe for analyzer tests involving ARC/retain semantics and bridge casts.  
Key symbols/deps: mock Foundation/CF declarations, `RetainPtr`, `OSObjectPtr`, `adoptNS/adoptCF`, `checked_objc_cast`, `dynamic_objc_cast`, `checked_cf_cast`, type-trait macros; study note is that this header encodes ownership through retain/release APIs and bridge annotations rather than C++ `RefPtr`.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-allowing-partially-destroyed.cpp`
Purpose: negative test ensuring partially-destroyed-safe wrappers are accepted by `UncountedCallArgsChecker`.  
Key symbols/deps: local `RefAllowingPartiallyDestroyed` and `RefPtrAllowingPartiallyDestroyed` wrappers, `object1()->someFunction()`, `object2()->someFunction()`; integration role is allowlist/trait coverage for alternate smart-pointer shapes.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor-ref-deref-on-diff-classes.cpp`
Purpose: `webkit.RefCntblBaseVirtualDtor` test where `ref` and `deref` are split across different classes in the hierarchy.  
Key symbols/deps: `RefCountedBase::ref`, `RefCounted<T>::deref`, `Base : RefCounted<Base>`, `Derived : Base`; study note is that the checker should still infer “ref-countable base” and require a virtual destructor on inherited polymorphic bases.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor-templates.cpp`
Purpose: extensive template-focused suite for `RefCntblBaseVirtualDtor`, including CRTP ref-counted bases, exotic delete patterns, and several good/bad derived hierarchies.  
Key symbols/deps: template `DerivedClassTmpl*`, namespace `WTF` mock `RefCounted`, `ExoticRefCounted`, `FancyDeref`, `ThreadSafeRefCounted`, `Bad*` variants; integration role is structural pattern recognition of deref-driven self-deletion, with risks around lambdas/helper functions that obscure the delete site.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-base-virtual-dtor.cpp`
Purpose: baseline `RefCntblBaseVirtualDtor` coverage for direct inheritance, suppression, templates, and non-refcountable lookalikes.  
Key symbols/deps: `RefCntblBase` with `ref/deref`, `Derived`, `DerivedWithVirtualDtor`, `[[clang::suppress]]`, fake bases with private/protected `ref/deref`; study note is that accessibility and exact pattern matching matter, so unrelated or non-public lookalikes should stay quiet.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-cntbl-crtp-base-no-virtual-dtor.cpp`
Purpose: CRTP/thread-destruction specialization regression tests for `RefCntblBaseVirtualDtor`.  
Key symbols/deps: `ThreadSafeRefCountedBase`, `ThreadSafeRefCounted<T, destructionThread>`, `ensureOnMainThread`, nested lambdas deleting `this`, and `Bad*` variants; integration role is verifying the checker can see through constexpr branches and lambda-wrapped deletes, while still flagging cases where deletion is constructed but never executed.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-countable-default-arg-nullptr.cpp`
Purpose: default-argument coverage for counted call-arg checking, distinguishing `nullptr` defaults from unsafe raw defaults.  
Key symbols/deps: `Obj::get`, `Obj::create`, `someFunction`, `otherFunction`, `anotherFunction`; study note is that the warning can attach to the declaration supplying the default, not only call sites.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/ref-ptr-accessor.cpp`
Purpose: minimal no-diagnostic test proving `.ptr()` on a `Ref` is accepted as a safe accessor.  
Key symbols/deps: `Ref item = RefCountable::create(); someFunction(item.ptr());`; integration role is single-behavior regression coverage.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/template-wrapper-call-arg.cpp`
Purpose: no-diagnostic test for wrapper templates returning `Ref<Obj>` and immediate protected member use.  
Key symbols/deps: `Wrapper<Ref<Obj>>::obj`, `wrapper.obj()->someFunction()`; study note is the checker must preserve protection through template return types and rvalue wrappers.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/trivial-code-check-asm-brk.cpp`
Purpose: negative test that an inline assembly crash path counts as trivial/non-lifetime-affecting code for call-arg analysis.  
Key symbols/deps: `__asm__ volatile ("brk #0xc471")`, `__builtin_unreachable`, `SomeObj::someWork`, `provide()->someWork()`; integration role is architecture-specific triviality modeling.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-call-arg.cpp`
Purpose: focused `UncheckedCallArgsChecker` test for a custom checked-pointer-capable base rather than the shared mocks.  
Key symbols/deps: `CanMakeCheckedPtrBase`, `CanMakeCheckedPtr`, `CheckedObject`, `provide()->doWork()`, and by-value temporary `CheckedObject()` to `const CheckedObject&`; study note is capability inference from `incrementCheckedPtrCount`/`decrementCheckedPtrCount` methods.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-local-vars.cpp`
Purpose: main `alpha.webkit.UncheckedLocalVarsChecker` suite for checked-pointer-capable locals, references, guardian scopes, assignments, globals/statics, loop/if init statements, and member-derived aliases.  
Key symbols/deps: `CheckedPtr`, `CheckedRef`, `downcast`, `localVar` from `mock-system-header.h`, `expected-warning`; integration role is local alias lifetime tracking, with key risks when guardians are mutated, reassigned, or bypassed after raw extraction.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/unchecked-members.cpp`
Purpose: `alpha.webkit.NoUncheckedPtrMemberChecker` suite for raw member declarations to checked-pointer-capable types.  
Key symbols/deps: raw pointer/reference fields, templated structs/unions, double-pointer containment, `[[clang::suppress]]`, safe `CheckedPtr`/`CheckedRef`; study note is the checker targets declarations, not uses, and also flags container members like `CheckedObj**`.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-co_await-assertion-failure.cpp`
Purpose: crash regression for `webkit.UncountedLambdaCapturesChecker` in a C++20 coroutine/lambda nesting shape.  
Key symbols/deps: forwarding template `foo`, nested `[&]` lambda, `co_await` on another lambda invocation; integration role is parser/AST robustness only.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-decl-protects-this-crash.cpp`
Purpose: regression for nested lambda capture analysis where other declaration-side captures coexist with unsafe `this` capture.  
Key symbols/deps: `bar([this](auto baz) { ... bar([this, foo = *baz, foo2 = !baz](...) { ... }); })`; study note is that complex init-captures should not hide raw `this` warnings.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures-find-lambda-crash.cpp`
Purpose: crash-only regression ensuring ordinary temporary construction does not confuse the lambda-finding logic.  
Key symbols/deps: `Foo` with non-trivial destructor, `bar(Foo(x, y))`; no checker semantics are exercised beyond stability.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-lambda-captures.cpp`
Purpose: comprehensive `webkit.UncountedLambdaCapturesChecker` suite for explicit/implicit captures of raw pointers, references, `this`, noescape callbacks, wrappers like `WTF::Function`, scope-exit helpers, visitors, nested lambdas, constructors/destructors, and template code.  
Key symbols/deps: local mock `std::ranges`, `WTF::Function`, `HashMap`, `ScopeExit`, `makeVisitor`, `call`, `callAsync`, `Ref`/`RefPtr` protection captures; study notes should separate truly escaping lambdas from immediate/noescape use, and watch for safe self-protection via `protectedThis = Ref{*this}` or `RefPtr{this}`.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-local-vars.cpp`
Purpose: main `alpha.webkit.UncountedLocalVarsChecker` suite for raw counted-pointer locals and aliases through guardians, casts, assignments, control-flow initializers, recursive functions, virtual-return helpers, and singleton exceptions.  
Key symbols/deps: `RefPtr`, `Ref`, `releaseNonNull`, `leakRef`, `std::exchange`, `Consumer`, `provide_ref_cntbl`; integration role is path-sensitive invalidation of guardian-derived locals, with many cases intentionally showing false-negative/false-positive boundaries in comments.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members-ref-deref-on-diff-classes.cpp`
Purpose: `webkit.NoUncountedMemberChecker` test for a class inheriting ref behavior from a base with `ref` and a templated base with `deref`.  
Key symbols/deps: `RefCountedBase`, `RefCounted<T>`, `TreeNode::m_parent`; study note is capability inference should still classify `TreeNode*` as ref-countable and ban raw member storage.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members-regression-46142.cpp`
Purpose: regression for incomplete-type handling in `NoUncountedMemberChecker`.  
Key symbols/deps: forward-declared `ClassWithoutADefinition`, `const ClassWithoutADefinition *foo`; integration role is making sure the checker does not over-eagerly diagnose opaque/incomplete members.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-members.cpp`
Purpose: primary `webkit.NoUncountedMemberChecker` suite for ref-countable raw members, references, unions, templates, system-header suppression, and double-pointer containment.  
Key symbols/deps: `RefCountable*`, `RefCountable&`, `RefPtr`, `Ref`, `MemberVariable` in system header, `[[clang::suppress]]`; study note is declaration-time classification, including `T**` members that indirectly store raw ref-countable pointers.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-obj-arg-std-array.cpp`
Purpose: no-diagnostic regression around `std::array` element access inside a ref-counted object method and through a `RefPtr` field.  
Key symbols/deps: custom `std::array`, `ArrayClass::Matrix`, `matrix->e()`, bounds abort helper; integration role is proving array indexing and temporary numeric access are treated as trivial.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-obj-arg.cpp`
Purpose: very large semantic classifier test for `UncountedCallArgsChecker`, separating “trivial” member functions from non-trivial ones on an uncounted `this`.  
Key symbols/deps: macros `CRASH_WITH_INFO`/`ASSERT`, dozens of `RefCounted::trivial*` and `nonTrivial*` methods, recursion patterns, constructors/destructors of helper types, system-header `os_log_msg`; this file is the key study artifact for the checker’s notion of harmless code motion vs. operations that may call unknown code, mutate ownership, or use non-trivial temporaries.

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/uncounted-obj-const-v-muable.cpp`
Purpose: const-vs-mutable member-call test showing that even `const` methods on an uncounted object may warn.  
Key symbols/deps: `Object::constFunc`, `Object::mutableFunc`, `Caller::m_obj`; study note is that this checker is not simply about C++ constness, but about lifetime safety of the `this` argument.

## `sources/llvm-project/clang/test/Analysis/DeleteWithNonVirtualDtor.cpp`
Purpose: analyzer test for `alpha.cplusplus.DeleteWithNonVirtualDtor`, tracking polymorphic objects deleted through non-virtual base pointers across assignments, casts, arrays, and helper calls.  
Key symbols/deps: `Virtual`/`NonVirtual` hierarchies, `create`, `sink`, reinterpret/C-style casts, expected notes and warnings; integration role is path-sensitive provenance tracking from allocation/cast to delete site.

## `sources/llvm-project/clang/test/Analysis/Inputs/errno_func.h`
Purpose: system-header input that defines `errno` as a macro calling a function.  
Key symbols/deps: `#pragma clang system_header`, `int *__errno_location();`, `#define errno (*__errno_location())`; used to test analyzer handling of function-backed `errno`.

## `sources/llvm-project/clang/test/Analysis/Inputs/errno_var.h`
Purpose: alternate system-header input declaring `errno` as an extern variable.  
Key symbols/deps: `extern int errno;`; integration role is coverage for libc variants where `errno` is not macro-expanded through a function.

## `sources/llvm-project/clang/test/Analysis/Inputs/llvm.h`
Purpose: lightweight LLVM support header simulator for analyzer tests involving `cast`, `dyn_cast`, `isa`, and `std::unique_ptr` overloads.  
Key symbols/deps: templates for `cast`, `dyn_cast_or_null`, `isa_and_nonnull`, inclusion of `system-header-simulator-cxx.h`; study note is that only declarations matter here, enabling analyzer modeling without real LLVM headers.

## `sources/llvm-project/clang/test/Analysis/Inputs/localization-pch.h`
Purpose: tiny precompiled-header input for localization checker tests.  
Key symbols/deps: `#define MyLocalizedStringInPCH(key) NSLocalizedString((key), @"")`; integration role is macro-origin/source-location coverage.

## `sources/llvm-project/clang/test/Analysis/Inputs/no-store-suppression.h`
Purpose: system-header input used to suppress false positives in stream extraction code.  
Key symbols/deps: `std::istream`, `operator>>`, EOF guard, `std::cin`; study note is that the deliberately odd `return;` in a reference-returning function exists only as mock test scaffolding.

## `sources/llvm-project/clang/test/Analysis/Inputs/overloaded-delete-in-header.h`
Purpose: header input for new/delete analyzer tests involving class-specific `operator delete`.  
Key symbols/deps: `DeleteInHeader::operator delete`, writes before and after `::operator delete(ptr)`; integration role is use-after-free detection across overloaded delete definitions in headers.

## `sources/llvm-project/clang/test/Analysis/Inputs/plist-macros-ctu.c`
Purpose: C input for plist/CTU macro expansion tests across multiple macro redefinitions.  
Key symbols/deps: macros `M`, `M1`, functions `F1/F2/F3` assigning null through different parameter names; study note is source-to-macro mapping rather than algorithmic behavior.

## `sources/llvm-project/clang/test/Analysis/Inputs/plist-macros-ctu.h`
Purpose: companion header for CTU macro-location testing.  
Key symbols/deps: `#define M_H *A = (int *)0` and inline `F_H`; integration role is cross-translation-unit plist source reporting.

## `sources/llvm-project/clang/test/Analysis/Inputs/qt-simulator.h`
Purpose: fake Qt system header for analyzer tests that need signal/slot, event, and timer APIs without full Qt.  
Key symbols/deps: `QObject::connectImpl`, `QCoreApplication::postEvent`, `QTimer::singleShotImpl`, `QMetaObject::Connection`; used as external API surface for modeling rather than runtime behavior.

## `sources/llvm-project/clang/test/Analysis/Inputs/some_system_globals.h`
Purpose: system-header declarations for immutable/mutable global-variable analyzer tests.  
Key symbols/deps: `my_const_system_global`, `my_mutable_system_global`; role is source-origin distinction between system and user globals.

## `sources/llvm-project/clang/test/Analysis/Inputs/some_user_globals.h`
Purpose: non-system counterpart to the previous header.  
Key symbols/deps: `my_const_user_global`, `my_mutable_user_global`; used to compare analyzer treatment of user-defined globals.

## `sources/llvm-project/clang/test/Analysis/Inputs/std-c-library-functions-POSIX.h`
Purpose: large POSIX libc declaration surface for the std-c-library-functions modeling tests.  
Key symbols/deps: typedefs, structs, transparent socket unions, and declarations for file, path, socket, time, pthread, and memory-mapping APIs; study note is that this is ABI/modeling input, so signature accuracy and platform constants matter more than implementation.

## `sources/llvm-project/clang/test/Analysis/Inputs/std-c-library-functions.h`
Purpose: base libc declarations and type constants shared by the POSIX extension header.  
Key symbols/deps: `size_t`, `ssize_t`, `FILE`, custom `EOF`/`AT_FDCWD`, and declarations for character classification, stdio, read/write, `getline`, `getenv`; integration role is analyzer library-function summaries.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx-std-locks.h`
Purpose: minimal system-header simulator for `std::mutex` and `std::lock_guard`.  
Key symbols/deps: `#pragma clang system_header`, `std::mutex::lock/unlock`, `lock_guard(std::mutex&)`; used in lock-state and suppression tests.

## `sources/llvm-project/clang/test/Analysis/Inputs/system-header-simulator-cxx-std-suppression.h`
Purpose: fake C++ standard-library system header containing deliberate bugs, used to verify hard-coded suppression/conservative modeling inside known std components.  
Key symbols/deps: `TRIGGER_DIV_BY_ZERO`, mock `std::list`, `basic_string`, random engine, `shared_ptr`, `sort`/`stable_sort`/`inplace_merge`; study note is that the “bad” bodies are intentional and should not produce user-facing diagnostics because they are inside simulated std headers.
