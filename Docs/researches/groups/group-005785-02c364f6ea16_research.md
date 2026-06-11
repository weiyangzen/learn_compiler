## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-members.cpp`
Purpose: exhaustive CodeGen coverage for `__declspec(dllexport)` on C++ members under MSVC, MinGW, and Cygwin ABIs. It checks normal/virtual/static/protected/private members, nested classes, static data members, special members, allocation functions, member function templates, member variable templates, and class-template member specializations, with `FileCheck` asserting linkage (`dso_local`, `weak_odr`, `linkonce_odr`), calling convention, mangling, COMDAT use, and whether export propagates or not.

Important symbols are `ExportMembers`, `ExportMembers::Nested`, `ExportSpecials`, `ExportInlineSpecials`, `ExportDefaultedDefs`, `ExportDefaultedInclassDefs`, `ExportAlloc`, `MemFunTmpl`, `MemVarTmpl`, and `ClassTmplMem<int>`. Dependencies are limited to Clang cc1 flags, ABI-specific mangling, and `malloc/free` for allocation tests. Integration role: regression net for Clang’s Windows DLL attribute lowering on member declarations/definitions and template instantiation paths. Risks/study notes: many checks encode ABI/version-specific behavior, especially MSVC 2013 vs 2015 defaulted in-class members and the fact that explicit specializations only export when explicitly annotated.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-missing-key.cpp`
Purpose: verifies GNU-style Windows targets still export RTTI/vtable artifacts for a `dllexport` class with no out-of-line key function. `QAbstractLayoutStyleInfo` is abstract, has inline virtuals, and the test expects exported `_ZTV...` plus linkonce typeinfo/type name symbols.

Key configuration is `x86_64-windows-gnu` and `x86_64-pc-cygwin`; there is no runtime dependency beyond ABI RTTI emission. Integration role: protects Clang’s Itanium/GNU object model when Windows export rules meet “missing key function” cases. Risk/study note: this is narrowly about class metadata emission, not method bodies; a change in key-function selection or vague linkage logic would break it.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-ms-friend.cpp`
Purpose: tests MS ABI treatment of friend functions carrying `dllexport`. It confirms a non-template friend defined inside a class (`friend1`) is emitted and exported, while friend function templates or friends defined inside class templates (`friend2`/`friend3`/`friend4`) are not emitted here.

Important symbols are `FuncFriend1`, `FuncFriend2`, and `FuncFriend3<T>::Inner`. Dependency is the `%ms_abi_triple` + `-fms-extensions` codegen path. Integration role: guards a subtle emission rule boundary between ordinary inline friend definitions and templated friend contexts. Risk/study note: this test is intentionally negative-heavy; failures usually mean over-eager emission rather than mangling issues.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-no-dllexport-inlines.cpp`
Purpose: compares default behavior against `-fno-dllexport-inlines` for inline members of exported classes and exported template instantiations. It checks that simple inline member bodies lose `dllexport` and become `linkonce_odr` under the flag, while inline functions with static locals still keep exported associated globals, and out-of-line definitions stay exported.

Key symbols are `ExportedClass`, `TemplateExportedClass<T>`, `TemplateNoAttributeClass<T>`, and `ImportedClass`. Dependencies are MSVC ABI codegen, optimization-sensitive `available_externally` emission for imported inline functions, and static-local symbol generation. Integration role: validates the front-end switch that suppresses exporting inlines without breaking static-local storage semantics. Risks/study notes: the test documents asymmetry between code bodies and their static locals, plus different behavior for explicit class instantiation vs plain use.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-pr26549.cpp`
Purpose: minimal regression for PR26549, where a trailing `dllexport` explicit instantiation previously crashed codegen. It uses `extern template struct MessageT<int>;` followed by `template struct __declspec(dllexport) MessageT<int>;` and checks exported assignment-operator emission.

Important symbol is `MessageT<int>`; the test is intentionally tiny and ends immediately after the instantiation to preserve the historical crash shape. Integration role: protects end-of-file finalization around exported explicit template instantiations. Risk/study note: this is mostly a crash/regression sentinel, not broad semantic coverage.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-unique-external.cpp`
Purpose: ensures `dllexport` is not propagated onto template instantiations whose arguments have unique external linkage, such as local classes or anonymous-namespace classes. The calls to `ExportedClassTemplate<LocalCRTP>::func` and `ExportedClassTemplate<AnonNSCRTP>::func` must not introduce exported declarations.

Important symbols are `ExportedClassTemplate<T>`, local `LocalCRTP`, and anonymous `AnonNSCRTP`. Dependencies are MSVC and PS4/PS5 name mangling differences. Integration role: constrains attribute propagation so Windows export logic does not mis-handle non-exportable local/anonymous types. Risk/study note: comments note MSVC still exports such symbols, so Clang is intentionally choosing safer cross-target behavior here.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport-vtable-thunks.cpp`
Purpose: checks that vtable-adjusting thunks created for exported classes are themselves emitted with export attributes on Windows GNU/Itanium and PS targets. It covers both multiple inheritance (`C : A, B`) and virtual inheritance (`Derived : virtual Base`).

Important symbols are thunk entry points `_ZThn8_N1C1mEv` and `_ZTv0_n24_N7Derived1mEv`. Dependencies are ABI thunk generation and target-specific `DSO_ATTRS` substitution in `FileCheck`. Integration role: protects export decoration on synthesized virtual-dispatch helpers, not just on primary methods. Risk/study note: failures here usually reflect thunk linkage/visibility bugs rather than class semantic issues.

## `sources/llvm-project/clang/test/CodeGenCXX/dllexport.cpp`
Purpose: the main broad-spectrum `dllexport` test for globals, functions, templates, classes, RTTI/vtables, inheritance, precedence vs `dllimport`, explicit/implicit instantiation, static locals, and many historical PR regressions across MSVC, GNU, Cygwin, PS4, and PS5. It encodes Clang’s expected Windows DLL-export semantics far beyond a single language feature.

Important symbols/configuration include helper macros (`USE`, `USEVAR`, `USEMEMFUNC`, `INST`, `INSTVAR`), exported globals/functions, template families (`VarTmpl`, `funcTmpl`, exported/imported class templates), many regression namespaces (`PR32992`, `InClassInits`, `pr34849`, `pr47683`), and classes such as `W`, `X`, `Z`, and `ACE_Service_Object`. Integration role: this is effectively an executable spec for export propagation, delayed emission, synthesized special members, COMDAT/vtable materialization, and ABI/version deltas like MSVC 2013 vs 2015. Risks/study notes: it mixes semantic rules and crash regressions, so edits can break seemingly unrelated checks; pay special attention to defaulted-member timing, partial specialization rules, and places where GNU/PS targets intentionally diverge from MSVC.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-dtor-thunks.cpp`
Purpose: verifies destructor-call selection for `dllimport` classes, especially whether Clang should call base destructors directly or rely on complete-destructor thunks. `testit()` constructs three imported types and the check ensures only the virtually-derived case calls the complete destructor `_D`.

Important symbols are `ImportIntroVDtor`, `ImportOverrideVDtor`, `ImportVBaseOverrideVDtor`, and declared imported destructor entry points. Dependencies are MSVC ABI destructor variants and constructor-alias support. Integration role: guards correct imported destructor thunk selection for cleanup codegen. Risk/study note: the distinction is inheritance-shape-sensitive; regressions tend to manifest as wrong thunk kind rather than missing import decoration.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-members.cpp`
Purpose: mirror-image of `dllexport-members.cpp`, covering `__declspec(dllimport)` on members, nested classes, special members, defaulted members, allocation functions, member templates, and member variables across MSVC/GNU/Cygwin plus `-O1` cases. It checks when imported declarations stay as `declare dllimport`, when inline definitions are still emitted locally on GNU targets, and when MSVC lowers them to `available_externally dllimport`.

Important symbols are `ImportMembers`, `ImportMembers::Nested`, `ImportSpecials`, `ImportInlineSpecials`, `ImportDefaulted`, `ImportDefaultedDefs`, `ImportAlloc`, `MemFunTmpl`, `MemVarTmpl`, and `ClassTmplMem<int>`. Dependencies include helper templates/macros (`USEMF`, `USEMV`, `USESPECIALS`), ABI-specific special-member lowering, and the `ForceNonTrivial` imported member used to force non-trivial defaulted operations. Integration role: defines Clang’s import semantics for member-level constructs and the target split between MS ABI and GNU behavior. Risks/study notes: some explicit-specialization tests are marked `FIXME` and disabled under `MSABI`, signaling known unsupported/unstable corners.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-memptr-global.cpp`
Purpose: tests global initialization of member-function pointers to methods of `dllimport` classes under the MSVC member-pointer representation rules. Non-virtual member pointers require dynamic initialization and trigger `-Wglobal-constructors`; virtual member pointers can be statically initialized with thunk symbols.

Important symbols are imported classes `Single`, `Multi`, `Virtual`, `General`, global member-pointer variables like `mp_single_nv`, and synthesized init functions such as `??__Emp_single_nv@@YAXXZ`. Dependencies are MS ABI member-pointer layouts, including the forced “general memptr model” via `static_assert(sizeof(void (General::*)()) == 16)`. Integration role: covers a codegen path where import attributes intersect with complex constant-vs-dynamic initialization logic. Risk/study note: this is both Sema and IR coverage; representation size changes or member-pointer lowering changes will alter both warnings and global layout.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-missing-key.cpp`
Purpose: GNU/Cygwin regression for imported abstract bases without a key function. `QObjectData` is `dllimport`, has a pure virtual destructor and non-virtual method use through `LocalClass`, and the test expects imported vtable emission plus local RTTI/type-name support.

Important symbols are `QObjectData`, `LocalClass`, and `call()`. Dependencies are Itanium-style RTTI/vtable emission on Windows GNU targets. Integration role: complements the export-side missing-key test by ensuring imported metadata gets `available_externally dllimport` rather than being fully emitted. Risk/study note: the interesting behavior is metadata linkage, not the member call itself.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-rtti.cpp`
Purpose: checks RTTI/vtable linkage for `dllimport` classes and related derived/local objects. It distinguishes a fully imported class with inline virtual (`S`), an imported class with out-of-line virtual declaration (`V`), and a class with only an imported virtual member (`W`).

Important symbols are MSVC RTTI fragments (`??_R*`, `??_S*`) and GNU `_ZTV`, `_ZTI`, `_ZTS` symbols. Dependencies are MSVC vs GNU/Cygwin RTTI models and object definitions `s`, `u`, `v`, `w` that force emission. Integration role: ensures import attributes are applied at the correct granularity to class metadata. Risk/study note: `W` is the key contrast case showing that an imported virtual member does not make the whole class metadata imported.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-runtime-fns.cpp`
Purpose: verifies which C++ runtime support functions are marked `dllimport` on different Windows ABIs. MSVC runtime entries like `_CxxThrowException`, `__std_terminate`, and `__RTDynamicCast` stay plain `dso_local`, while Itanium-on-Windows imports `__cxa_throw`, `__cxa_begin_catch`, `_ZSt9terminatev`, and `__dynamic_cast`; MinGW does not.

Important symbols are `foo1`, `foo2`, `foo3`, plus the runtime entry points they trigger. Dependencies are exception-enabled codegen, RTTI/dynamic-cast lowering, and target triple differences (`windows-msvc`, `windows-itanium`, `windows-gnu`). Integration role: locks down ABI-specific runtime declaration attributes, which affects linker behavior and runtime interop. Risk/study note: this is easy to regress when centralizing runtime decl creation because the correct answer differs by C++ ABI, not just by OS.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-template-sdm.cpp`
Purpose: regression for PR37232 about propagation of DLL attributes from derived/exported-imported classes to static data members of template specializations. It shows that propagated `dllimport` affects template methods but not base template static data members, while propagated `dllexport` does apply to those static members.

Important symbols are `A<T>::csdm`, `A<T>::sdm`, `Exporter`, `B<T>`, and `C<T>`, with `DLLATTR` switching between import/export modes. Dependencies are MSVC codegen for constexpr/static data member instantiation and attribute propagation through inheritance and forward declarations. Integration role: captures a nuanced policy distinction between methods and static data members for template specializations. Risk/study note: the comments explicitly document intended asymmetry; “fixing” it uniformly would break expected behavior.

## `sources/llvm-project/clang/test/CodeGenCXX/dllimport-unique-external.cpp`
Purpose: import-side counterpart to the unique-external export test, ensuring `dllimport` is not applied to template instantiations involving local or anonymous-namespace classes. Calls to `ImportedClassTemplate<LocalCRTP>::func` and `ImportedClassTemplate<AnonNSCRTP>::func` must not go through imported declarations.

Important symbols are `ImportedClassTemplate<T>`, `LocalCRTP`, and `AnonNSCRTP`. Dependencies are MSVC and PS target mangling plus Windows DLL-import attribute propagation rules. Integration role: prevents invalid import decoration on symbols that cannot have ordinary external linkage. Risk/study note: comments note MSVC still expects an external definition, so the test is about Clang IR attributes, not guaranteeing identical MSVC front-end behavior.
